---
title: 建立OAuth Server with OpenIddict(11)
date: 2026-11-27 14:49:37
password: 7533967
categories:
  - 後端開發
tags:
  - OAuth
  - OpenIddict
---
##### 接續上一篇...
##### 此篇主要再把MockPnp的部分，實作到真正的PNP專案上
<!-- more -->


#
#
#
---
## POST /api/internal/sso/token-status
這一步在做什麼

Authorization Server 在 refresh_token 換新時，會呼叫這支 API 問「這個使用者在 PNP 登出了嗎？」。目前是由 MockPnp 回答，這一步讓真正的 PNP 來回答。

這也是第一次驗證「同一個 HMAC 元件、兩把不同密鑰」的設計：這支 API 用密鑰 B（Authorization Server 的那組），密鑰 A（MCP Server 的那組）打不進來。這一步不需要新資料表，只查詢既有的 SQL Server。

1. 取得密鑰 B
密鑰 B 要和 Authorization Server 目前使用的值相同（只會顯示在你自己的畫面上）：
``` bash
cd D:\Homer\Project\OAuth\OAuth.AuthorizationServer
dotnet user-secrets list | Select-String 'IdentityProviders:Pnp:HmacSecret'
```

2. 本機密鑰檔加上密鑰 B：PCBRepairNavi/InternalApi.secrets.config

PNP 會和兩個角色溝通，兩者都是對方呼叫 PNP 的內部 API，各用一把不同的 HMAC 密鑰：
1. MCP Server（Resource Server）：PNP 是資料來源。MCP Server <span style="color: red;">以密鑰 A 呼叫 PNP 的內部 API（如 ecn-rcn）</span>，PNP 回傳資料，由 MCP Server 包裝成 MCP Tool 的結果。
2. OAuth Server（Authorization Server）：PNP 是身分來源。使用者登入時，PNP 透過瀏覽器把一次性的 bridgeCode 交給 OAuth Server，OAuth Server 再<span style="color: red;">以密鑰 B 呼叫 PNP 的 redeem 換回使用者身分</span>；refresh 時以 token-status 確認使用者是否已在 PNP 登出。Authorization Code 是 OAuth Server 發給 MCP Client 的，不會經過 PNP。

在 PCBRepairNavi/InternalApi.secrets.config的 appSettings 裡加一行（原本的 InternalApi.McpHmacSecret 保留）：
``` xml
<?xml version="1.0" encoding="utf-8"?>
<appSettings>
  <add key="InternalApi.McpHmacSecret" value="<密鑰 A，維持原值>" />
  <add key="InternalApi.SsoHmacSecret" value="<步驟 1 查到的密鑰 B>" />
</appSettings>
```
改完一定要驗證 XML 格式（格式錯誤會讓整個網站無法啟動）：
``` bash
[xml](Get-Content 'D:\Homer\Project\PCBNavigatePortal\PCBRepairNavi\InternalApi.secrets.config' -Raw) | Out-Null; 'XML OK'
```


| 交換的東西 | 方向 | 說明 |
|---|---|---|
| `bridgeCode` | PNP → OAuth Server（透過瀏覽器轉址） | 使用者在 PNP 已登入，PNP 發一張一次性取貨單 |
| 身分資料（`userName`、`siteCode`、`tokenId`…） | PNP → OAuth Server（redeem，伺服器對伺服器，HMAC 密鑰 B） | OAuth Server 拿 `bridgeCode` 來換，PNP 回答「這是誰」 |
| 登出狀態（`active`） | PNP → OAuth Server（token-status，伺服器對伺服器，HMAC 密鑰 B） | refresh 時，OAuth Server 問「他登出了嗎」 |
| Authorization Code | OAuth Server → MCP Client（透過瀏覽器轉址到 `localhost:5056/callback`） | 和 PNP 無關 |

流程上的位置（docs/MCP-EndToEnd-Flow.md）：
⑦ 瀏覽器 → PNP /sso/bridge：PNP 確認已登入，發 bridgeCode → 302 回 OAuth Server（bridgeCode 給 OAuth Server）
⑧ OAuth Server → PNP redeem：用 bridgeCode 換身分資料（PNP → OAuth Server）
⑩ OAuth Server：簽發 Authorization Code → 302 到 Claude Code 的 callback（給 MCP Client，不是給 PNP）

3. 新增 PCBRepairNavi/Controllers/InternalSsoApiController.cs
用 VS 的「加入 → 新增項目」建立，舊式 csproj 才會加上 <Compile Include>。
``` csharp
using Newtonsoft.Json;
using PCBRepairNavi.Filters;
using PCBRepairNavi.Repository;
using PCBRepairNavi.Services;
using PCBRepairNavi.Services.Interfaces;
using System;
using System.Text;
using System.Web.Mvc;

namespace PCBRepairNavi.Controllers
{
    /// <summary>
    /// Authorization Server（OAuth repo）→ PNP 的 SSO 內部 API（OAuth repo docs/OAuth2.1-MCP-AuthServer-Design.md 第4.4節）。
    /// 刻意繼承 Controller 而非 BaseController：呼叫端是伺服器，沒有 .ASPXAUTH；存取控制由 [InternalApiHmac] 負責。
    /// 刻意不套用 CSRF 驗證（伺服器對伺服器），理由見 InternalApiHmacAttribute。
    /// 路徑必須在 /api/ 底下：Web.config 全站 &lt;deny users="?" /&gt;，只有 &lt;location path="api"&gt; 允許未登入的請求。
    /// 使用密鑰 B（InternalApi.SsoHmacSecret），與 MCP Server 的密鑰 A 分開：一組外洩只影響一條路徑。
    /// </summary>
    [RoutePrefix("api/internal/sso")]
    [InternalApiHmac("InternalApi.SsoHmacSecret")]
    public class InternalSsoApiController : Controller
    {
        private readonly ILogService _logService;

        public InternalSsoApiController(ILogService logService)
        {
            _logService = logService;
        }

        /// <summary>
        /// 撤銷查詢：refresh_token 換新時，Authorization Server 確認使用者是否已在 PNP 登出
        /// </summary>
        [HttpPost]
        [Route("token-status")]
        public ActionResult TokenStatus()
        {
            TokenStatusRequest req = null;
            try
            {
                string body = HttpContext.Items[InternalApiHmacAttribute.RawBodyItemKey] as string;
                req = JsonConvert.DeserializeObject<TokenStatusRequest>(body);
            }
            catch (Exception)
            {
                req = null;   // JSON 格式錯誤、數字溢位 → 400
            }

            if (req == null || !req.TokenId.HasValue || req.TokenId.Value <= 0)
            {
                Log("TokenId=- Result=BadRequest");
                return JsonStatus(400, new { message = "Bad Request" });
            }

            try
            {
                bool active = MSSQLDataContext.IsTokenActive(req.TokenId.Value);
                Log($"TokenId={req.TokenId.Value} Active={active}");
                return JsonStatus(200, new { active });
            }
            catch (Exception ex)
            {
                ErrorLog.LogError(ex, "[InternalSsoApiController.TokenStatus]");
                Log($"TokenId={req.TokenId.Value} Result=Error");
                // 查不到狀態時不可回 active=true；回非 200，Authorization Server 會拒絕 refresh（fail-closed）
                return JsonStatus(503, new { message = "Service Unavailable" });
            }
        }

        private ContentResult JsonStatus(int statusCode, object payload)
        {
            Response.StatusCode = statusCode;
            Response.TrySkipIisCustomErrors = true;
            return Content(JsonConvert.SerializeObject(payload), "application/json", Encoding.UTF8);
        }

        private void Log(string message)
        {
            try
            {
                _logService.Log("[InternalApi][sso.token-status] " + message);
            }
            catch
            {
                // log 失敗不可影響回應
            }
        }

        private class TokenStatusRequest
        {
            public int? TokenId { get; set; }
        }
    }
}
```

4. 建置，再用 tp-caevm-vt01(TEST) 發行到 /PNP

發行前再確認一次步驟 2 的 XML OK。

幾個重點說明

1. 同一個 filter，換一個設定名稱：[InternalApiHmac("InternalApi.SsoHmacSecret")]。第一階段寫的元件一行都不用改，這就是當初讓 filter 用建構子參數指定密鑰名稱的原因。
2. 密鑰 B 和 Authorization Server 是同一個值：Authorization Server 用它簽章，PNP 用它驗章。目前 MockPnp 也使用同一個值，所以之後從 MockPnp 切換到 PNP 時，Authorization Server 的密鑰不用改。
3. int? TokenId，而不是 int：用 nullable 才分得出「沒送 tokenId」（null）和「送了 0」。數字超過 int 範圍時，Json.NET 會拋例外，被 catch 轉成 400，不會變成 500（SECURITY.md §4 整數溢位的同樣精神）。
4. 查詢失敗回 503，不回 {"active": true}：這是 fail-closed（出錯時往安全的方向倒）。資料庫連不上時，寧可讓使用者重新登入，也不能讓已登出的人繼續換新 token。
5. 直接呼叫 MSSQLDataContext.IsTokenActive：這是 BaseController 防登出重播攻擊所用的同一個方法（SECURITY.md §7.2），判斷標準完全一致。它只是查詢，符合「SQL Server 只能查詢」的限制。
6. 路徑和 MockPnp 相同：/api/internal/sso/token-status 和 MockPnp、設計文件第 4.4 節完全一致。之後切換到正式 PNP 時，Authorization Server 不用改程式，只要改註冊檔的網址（交接文件第 8.6 節）。
7. 兩個 Controller 有重複的 JsonStatus：只有 5 行，先保留重複，等 redeem 加進來時再考慮抽成共用的基底類別。

測試步驟

沿用第一階段的 D:\Homer\Test\Invoke-PnpInternalApi.ps1。先設定兩把密鑰到環境變數（只對目前的視窗有效）：
``` bash
$env:PNP_SSO_HMAC_SECRET = '<密鑰 B>'
$env:PNP_MCP_HMAC_SECRET = '<密鑰 A>'
cd D:\Homer\Test
$base = 'https://tp-caevm-vt01.corpnet.asus/PNP/'
```
{% asset_image params_setting.jpg params_setting %}


| # | 指令 | 驗證什麼 |
|:---:|---|---|
| 1 | `.\Invoke-PnpInternalApi.ps1 -BaseUrl $base -RelativePath 'api/internal/sso/token-status' -Body '{"tokenId":1}' -Secret $env:PNP_SSO_HMAC_SECRET` | 密鑰 B 可以呼叫；能查詢 SQL Server 的 UserToken |
| 2 | 同 #1，但 `-Secret $env:PNP_MCP_HMAC_SECRET` | 密鑰 A 打不進 SSO 的 API，證明兩把密鑰確實分開 |
| 3 | 同 #1，但 `-Body '{"tokenId":"abc"}'` | 輸入驗證 |
| 4 | `.\Invoke-PnpInternalApi.ps1 -BaseUrl $base -Body '{"bomNo":"60NR0BV0-MB5010","userName":"ucs\\mcp-test"}' -Secret $env:PNP_MCP_HMAC_SECRET` | 第一階段的 ecn-rcn 沒有被影響（回歸測試） |


請執行後確認

- [ ] 發行前 XML OK
- [ ] 部署後，PNP 既有頁面可以正常開啟（網站有正常啟動）
- [ ] #1：HTTP/1.1 200，{"active":false}（tokenId 1 剛好還在登入中的話，也可能是 true）
- [ ] #2：HTTP/1.1 401，{"message":"Unauthorized"}
- [ ] #3：HTTP/1.1 400，{"message":"Bad Request"}
- [ ] #4：HTTP/1.1 200，{"items":[...]}
- [ ] 結果不如預期的話，請貼上 curl 的狀態列和 header（不需要貼 X-Signature），以及 log 裡對應的那幾行

測試結果
1. api [token-status] 測試
{% asset_image api_token-status_test.jpg api_token-status_test %}

2. Secret換成[PNP_MCP_HMAC_SECRET]，回應401。
{% asset_image api_token-status_test_2.jpg api_token-status_test_2 %}

3. 錯誤格式TokenId測試。
{% asset_image api_token-status_test_3.jpg api_token-status_test_3 %}

4. api [ecn-rcn] 回歸測試
{% asset_image api_token-status_test_4.jpg api_token-status_test_4 %}
#
#
#
---
## bridgeCode 存放元件（介面 + 記憶體實作 + 契約測試）

這一步在做什麼

建立 bridgeCode 的「保管箱」：

- IBridgeCodeStore：保管箱的規格（存入、取出並作廢、清除過期）。之後 /sso/bridge、redeem 只依賴這個介面。
- InMemoryBridgeCodeStore：測試機用的記憶體實作。
- 契約測試：一組「任何實作都必須通過」的測試。這一步先跑記憶體實作；之後的 PostgreSQL 實作會跑同一組測試。

這一步只寫元件和單元測試，不部署、不接上 Unity。Unity 註冊和 Web.config 的切換設定，在下一步 /sso/bridge 真正用到它時再加。

1. 新增 PCBRepairNavi/Services/Sso/BridgeCodeEntry.cs
``` csharp
using System;

namespace PCBRepairNavi.Services.Sso
{
    /// <summary>
    /// 一筆 bridgeCode（OAuth repo docs/OAuth2.1-MCP-AuthServer-Design.md 第4.1節）。
    /// 只存 code 的雜湊，不存原文；時間一律 UTC
    /// </summary>
    public class BridgeCodeEntry
    {
        /// <summary>SHA256(bridgeCode) 小寫16進位</summary>
        public string CodeHash { get; set; }

        /// <summary>發 code 時的 nonce，redeem 時比對</summary>
        public string Nonce { get; set; }

        /// <summary>到期時間（發出後 60 秒）</summary>
        public DateTime ExpiresAtUtc { get; set; }

        public string UserName { get; set; }

        public string SiteCode { get; set; }

        public int TokenId { get; set; }

        public DateTime TicketExpirationUtc { get; set; }
    }
}
```

2. 新增 PCBRepairNavi/Services/Sso/IBridgeCodeStore.cs
``` csharp
using System;

namespace PCBRepairNavi.Services.Sso
{
    /// <summary>
    /// bridgeCode 的儲存。實作必須保證「單次使用」在並行請求下仍成立：
    /// 同一個 code 同時兌換多次，只有一個請求能取得。
    /// 目前實作：InMemoryBridgeCodeStore（測試機，單一主機）；PostgreSQL 實作（正式環境，多主機共用）待新增
    /// </summary>
    public interface IBridgeCodeStore
    {
        /// <summary>儲存一筆 bridgeCode（只存雜湊）。CodeHash 已存在或無法儲存時回傳 false</summary>
        bool Create(BridgeCodeEntry entry);

        /// <summary>
        /// 原子性地取出並作廢：codeHash 存在、未使用、未過期時回傳該筆資料，否則回傳 null。
        /// 不論是否過期，取出後即作廢，不可再次兌換
        /// </summary>
        BridgeCodeEntry TryRedeem(string codeHash, DateTime nowUtc);

        /// <summary>刪除已過期的資料，回傳刪除筆數</summary>
        int DeleteExpired(DateTime nowUtc);
    }
}
```

3. 新增 PCBRepairNavi/Services/Sso/InMemoryBridgeCodeStore.cs
``` csharp
using System;
using System.Collections.Concurrent;

namespace PCBRepairNavi.Services.Sso
{
    /// <summary>
    /// 記憶體實作：只適用單一主機、單一程序（測試機）。
    /// 多主機時 A 主機發的 code 在 B 主機查不到，正式環境不可使用。
    /// 必須註冊為單例（Unity ContainerControlledLifetimeManager），否則每個請求各有一份字典
    /// </summary>
    public class InMemoryBridgeCodeStore : IBridgeCodeStore
    {
        // 上限：避免大量未兌換的 code 佔滿記憶體（正常情況下 60 秒內就會被兌換或過期）
        private const int MaxEntries = 10000;

        private readonly ConcurrentDictionary<string, BridgeCodeEntry> _entries =
            new ConcurrentDictionary<string, BridgeCodeEntry>(StringComparer.Ordinal);

        public bool Create(BridgeCodeEntry entry)
        {
            if (entry == null || string.IsNullOrEmpty(entry.CodeHash))
            {
                return false;
            }

            if (_entries.Count >= MaxEntries)
            {
                DeleteExpired(DateTime.UtcNow);
                if (_entries.Count >= MaxEntries)
                {
                    return false;
                }
            }

            return _entries.TryAdd(entry.CodeHash, entry);
        }

        public BridgeCodeEntry TryRedeem(string codeHash, DateTime nowUtc)
        {
            if (string.IsNullOrEmpty(codeHash))
            {
                return null;
            }

            // TryRemove 是原子操作：同一個 key 並行呼叫時，只有一個會成功取出
            if (!_entries.TryRemove(codeHash, out BridgeCodeEntry entry))
            {
                return null;
            }

            // 已取出即作廢；過期的不回傳
            return entry.ExpiresAtUtc > nowUtc ? entry : null;
        }

        public int DeleteExpired(DateTime nowUtc)
        {
            int deleted = 0;
            foreach (var pair in _entries)
            {
                if (pair.Value.ExpiresAtUtc <= nowUtc && _entries.TryRemove(pair.Key, out _))
                {
                    deleted++;
                }
            }
            return deleted;
        }
    }
}
```

4. 新增 PCBRepairNavi.Tests/BridgeCodeStoreContractTests.cs
``` csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;
using PCBRepairNavi.Models.Sso;
using PCBRepairNavi.Services;
using PCBRepairNavi.Services.Sso;
using System;
using System.Linq;
using System.Threading.Tasks;

namespace PCBRepairNavi.Tests
{
    /// <summary>
    /// IBridgeCodeStore 的契約測試：所有實作（記憶體、PostgreSQL）都必須通過同一組測試，
    /// 保證切換實作時行為完全一致。
    /// 新增實作時，只要新增一個繼承此類別的 [TestClass] 並實作 CreateStore()，下列測試會自動套用。
    ///
    /// bridgeCode 的安全要求（OAuth repo docs/OAuth2.1-MCP-AuthServer-Design.md 第4.1、4.2節；Handoff-ResourceServer.md 第8.5節）：
    ///   1. 單次使用：取出即作廢，被攔截的 code 不能重複兌換
    ///   2. 短效：60 秒後失效
    ///   3. 並行安全：同一個 code 同時兌換多次，只有一個請求能取得
    /// </summary>
    public abstract class BridgeCodeStoreContractTests
    {
        /// <summary>固定的「現在」時間：測試結果不受執行時間影響</summary>
        private static readonly DateTime Now = new DateTime(2026, 11, 27, 8, 0, 0, DateTimeKind.Utc);

        /// <summary>由子類別提供要測試的實作；每個測試都建立新的實例，彼此不互相影響</summary>
        protected abstract IBridgeCodeStore CreateStore();

        /// <summary>建立一筆測試資料；nonce 依 hash 產生，方便確認取回的是同一筆</summary>
        private static BridgeCodeEntry NewEntry(string hash, DateTime expiresAtUtc)
        {
            return new BridgeCodeEntry
            {
                CodeHash = hash,
                Nonce = "nonce-" + hash,
                ExpiresAtUtc = expiresAtUtc,
                UserName = "ucs\\tester",
                SiteCode = "TW",
                TokenId = 123,
                TicketExpirationUtc = Now.AddHours(12),
            };
        }

        /// <summary>
        /// 正常流程：存入一個未過期的 code，兌換時能取回同一筆資料，而且欄位內容正確。
        /// 抓得到的錯誤：存入或取出時遺失、搞混欄位（例如 PostgreSQL 實作的欄位對應寫錯）。
        /// </summary>
        [TestMethod]
        public void TryRedeem_ValidCode_ReturnsEntry()
        {
            var store = CreateStore();
            Assert.IsTrue(store.Create(NewEntry("h1", Now.AddSeconds(60))));

            var entry = store.TryRedeem("h1", Now);

            Assert.IsNotNull(entry);
            Assert.AreEqual("nonce-h1", entry.Nonce);
            Assert.AreEqual("ucs\\tester", entry.UserName);
            Assert.AreEqual(123, entry.TokenId);
        }

        /// <summary>
        /// 單次使用：同一個 code 第一次兌換成功，第二次必須失敗。
        /// 抓得到的錯誤：兌換後沒有作廢（例如記憶體版用 TryGetValue 而不是 TryRemove、
        /// PostgreSQL 版沒有把 used 設為 true），被攔截的 code 就能重複使用。
        /// </summary>
        [TestMethod]
        public void TryRedeem_SecondTime_ReturnsNull()
        {
            var store = CreateStore();
            store.Create(NewEntry("h2", Now.AddSeconds(60)));

            Assert.IsNotNull(store.TryRedeem("h2", Now));
            Assert.IsNull(store.TryRedeem("h2", Now));//不能重複取得bridge code。
        }

        /// <summary>
        /// 過期即失效，而且過期的那次兌換也會讓 code 作廢。
        /// 第一次在到期後 1 秒兌換 → 失敗；接著把時間倒回到期前再兌換 → 仍然失敗，
        /// 證明「取出即作廢，不論是否通過檢查」（與 MockPnp 行為一致）。
        /// 抓得到的錯誤：沒檢查到期時間；或過期時只回傳 null 卻沒有作廢，留下可再利用的資料。
        /// </summary>
        [TestMethod]
        public void TryRedeem_Expired_ReturnsNullAndConsumes()
        {
            var store = CreateStore();
            store.Create(NewEntry("h3", Now.AddSeconds(60)));

            Assert.IsNull(store.TryRedeem("h3", Now.AddSeconds(61)));
            Assert.IsNull(store.TryRedeem("h3", Now));   // 過期那次已作廢，倒回時間也拿不到
        }

        /// <summary>
        /// 不存在的 code（例如攻擊者亂猜或竄改過的值）必須回傳 null，不可拋出例外。
        /// 抓得到的錯誤：查無資料時拋例外，讓 redeem 端點回 500 而不是 400。
        /// </summary>
        [TestMethod]
        public void TryRedeem_UnknownCode_ReturnsNull()
        {
            Assert.IsNull(CreateStore().TryRedeem("not-exist", Now));
        }

        /// <summary>
        /// 同一個 codeHash 不可存入兩次，第二次回傳 false。
        /// 抓得到的錯誤：重複時默默覆蓋，讓舊 code 綁定的身分被換掉；
        /// 或 PostgreSQL 版沒有主鍵／唯一索引，造成同一個 code 對應多筆資料。
        /// </summary>
        [TestMethod]
        public void Create_DuplicateHash_ReturnsFalse()
        {
            var store = CreateStore();
            Assert.IsTrue(store.Create(NewEntry("h4", Now.AddSeconds(60))));
            Assert.IsFalse(store.Create(NewEntry("h4", Now.AddSeconds(60))));
        }

        /// <summary>
        /// 並行安全：20 個請求同時兌換同一個 code，只能有 1 個成功。
        /// 這是 IBridgeCodeStore 最關鍵的要求：模擬攻擊者攔截到 code 後，與合法請求同時送出。
        /// 抓得到的錯誤：「先查詢、再刪除／更新」分成兩步（不是原子操作），
        /// 多個請求可能同時通過查詢，全部拿到資料。
        /// 註：並行測試有機率性，錯誤的實作偶爾也可能剛好只有 1 個成功；
        /// 但正確的實作一定每次都通過。
        /// </summary>
        [TestMethod]
        public void TryRedeem_Concurrent_OnlyOneSucceeds()
        {
            var store = CreateStore();
            store.Create(NewEntry("h5", Now.AddSeconds(60)));

            var tasks = Enumerable.Range(0, 20)
                .Select(_ => Task.Run(() => store.TryRedeem("h5", Now)))
                .ToArray();
            Task.WaitAll(tasks);

            Assert.AreEqual(1, tasks.Count(t => t.Result != null));
        }

        /// <summary>
        /// 清除過期資料：只刪除已過期的，未過期的仍然可以兌換，並回傳正確的刪除筆數。
        /// 抓得到的錯誤：時間比較方向寫反，把有效的 code 刪掉（使用者登入到一半失敗）；
        /// 或過期資料永遠不被清除，資料表／記憶體持續增長。
        /// </summary>
        [TestMethod]
        public void DeleteExpired_RemovesOnlyExpired()
        {
            var store = CreateStore();
            store.Create(NewEntry("expired", Now.AddSeconds(-1)));
            store.Create(NewEntry("valid", Now.AddSeconds(60)));

            Assert.AreEqual(1, store.DeleteExpired(Now));
            Assert.IsNotNull(store.TryRedeem("valid", Now));
        }
    }

    /// <summary>
    /// 以記憶體實作執行契約測試（測試機使用）。
    /// 每個測試呼叫 CreateStore() 都會建立新的實例，所以測試之間的資料不會互相干擾。
    /// </summary>
    [TestClass]
    public class InMemoryBridgeCodeStoreTests : BridgeCodeStoreContractTests
    {
        protected override IBridgeCodeStore CreateStore()
        {
            return new InMemoryBridgeCodeStore();
        }
    }
}
```

幾個重點說明

1. 介面比交接文件的提案多了 nowUtc 參數：和第一階段 InternalApiSignature.Verify(..., nowUnixSeconds) 同樣的想法，讓測試能精準控制「現在幾點」，例如 Now.AddSeconds(61) 測過期。正式呼叫時傳 DateTime.UtcNow。
2. TryRemove 天生原子性：交接文件要求「取出並作廢」必須是單一動作，不能先查再改，否則兩個並行請求可能都通過檢查。ConcurrentDictionary.TryRemove 就是這種單一動作，同一個 key 同時被呼叫 20 次，只有一次會拿到。PostgreSQL 實作則會用 UPDATE ... RETURNING 達到同樣的效果。
3. 過期的 code 一樣會被作廢：TryRedeem 先取出，再判斷是否過期。所以第一次就算失敗（過期），這個 code 也不能再用，和 MockPnp 的行為一致（交接文件第 8.5 節：「code 一旦取出即作廢，不論後續比對是否通過」）。
4. nonce 比對不在保管箱裡：保管箱只負責「取出並作廢」，比對 nonce 是 redeem 端點的工作（交接文件第 8.5 節的設計）。
5. 契約測試：比喻是「保管箱的驗收標準」。記憶體版、PostgreSQL 版都要通過同一份驗收，才能保證切換實作時行為完全一樣。MSTest 會執行抽象基底類別裡的 [TestMethod]，所以之後新增 PostgresBridgeCodeStoreTests : BridgeCodeStoreContractTests 時，7 個測試就自動套用。
6. MaxEntries 上限：正常情況下，code 60 秒內就會被兌換或過期。這個上限是防止有人大量呼叫 /sso/bridge 卻不兌換，讓記憶體一直增加。
7. 必須是單例：類別註解裡寫明了。下一步註冊 Unity 時，會用 ContainerControlledLifetimeManager。如果誤註冊成每次建立新的實例，每個請求都會有自己的字典，redeem 就永遠查不到。這種錯誤在第一次整合測試時就會發現。

測試步驟

1. 用 VS「加入 → 新增項目」建立 4 個檔案：先在 PCBRepairNavi/Services/ 底下新增 Sso 資料夾，再放入 3 個檔案；測試檔放在 PCBRepairNavi.Tests。然後建置方案。這一步驗證 C# 7.3 相容、<Compile Include> 有加上。
2. 測試總管執行 InMemoryBridgeCodeStoreTests。這一步驗證記憶體實作符合契約。
3. 刻意改壞：把 TryRedeem 的 _entries.TryRemove(codeHash, out BridgeCodeEntry entry) 改成 _entries.TryGetValue(codeHash, out BridgeCodeEntry entry)（只讀不刪），重跑測試，然後改回來。這一步驗證測試真的能抓到「單次使用」被破壞。

請執行後確認

- [ ] 建置成功
- [ ] InMemoryBridgeCodeStoreTests 的 7 個測試全部通過，之前的測試也都還通過（全部共 16 個）
- [ ] 改成 TryGetValue 後，TryRedeem_SecondTime_ReturnsNull、TryRedeem_Expired_ReturnsNullAndConsumes、TryRedeem_Concurrent_OnlyOneSucceeds 失敗；改回來後全部恢復通過
