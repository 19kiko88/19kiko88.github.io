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
##### 此篇主要再把MockPnp的部分，實作到真正的PNP專案上。最後再讓 Authorization Server 改用 PNP，跑完整流程
- POST /api/internal/sso/token-status
- bridgeCode 存放元件（介面 + 記憶體實作 + 契約測試）
- GET /sso/bridge
- POST /api/internal/sso/redeem
- 讓 Authorization Server 改用 PNP，跑完整流程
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
#
#
#
---
## GET /sso/bridge

這一步在做什麼

這是取代 MockPnp 的核心：瀏覽器從 Authorization Server 被導到 PNP 的 /sso/bridge 時，PNP 會：

1. 檢查 return_url 在白名單內
2. 確認使用者已登入 PNP，而且這次登入沒有被登出（IsTokenActive）
3. 產生一次性的 bridgeCode，存進第 2 步的保管箱（綁定 nonce）
4. 把瀏覽器導回 return_url?bridgeCode=...&nonce=...

對照 docs/MCP-EndToEnd-Flow.md，這是流程 ⑦。

這一步單獨測試 bridge：用瀏覽器打 PNP 的 bridge，確認有發出 code 並導回。redeem（兌換 code）在下一步，所以這一步還不會跑完整的登入流程。

先說明兩個設計決定
1. 未登入時，不需要自己寫導向登入頁的程式
Web.config:203 的全站 `<deny users="?" />` 會在請求進到 MVC 之前，就把未登入的請求導向 /Account/Login?ReturnUrl=...。這和內部 API 剛好相反：內部 API 靠 `<location path="api">`(<span style="color: red;">網址路徑包含api及api之後的路由，例如：./api/internal</span>) 放行，bridge 刻意不放在 /api/ 底下，就是要讓這條全站規則替我們擋未登入的請求。程式只需要處理「已登入，但 token 已被登出」的情況。

2. 存放元件未設定時，只讓 SSO 失敗，不讓整個網站失敗
之前我提過「設定值無法辨識時，網站啟動就拋例外（fail fast）」。但 PostgreSQL 實作還沒寫，Web.config 的預設值又是 PostgreSql。如果照原本的設計，這個分支一旦部署到其他環境，整個 PNP 都會啟動失敗，這違反你「不要影響現有功能」的要求。所以改成：只在設定為 InMemory 時註冊；其他值不註冊，/sso/bridge 回 503 並記錄原因，PNP 其他功能完全不受影響。

1. 新增 PCBRepairNavi/Helpers/BridgeCodeHelper.cs

下一步的 redeem 也會用到同一個雜湊方法，所以獨立成一個 helper。
``` csharp
using System;
using System.Security.Cryptography;
using System.Text;

namespace PCBRepairNavi.Helpers
{
    /// <summary>
    /// bridgeCode 的產生與雜湊（OAuth repo docs/OAuth2.1-MCP-AuthServer-Design.md 第4.1、4.2節）。
    /// bridge 產生 code 並只儲存雜湊；redeem 以相同方法計算雜湊後查詢
    /// </summary>
    public static class BridgeCodeHelper
    {
        /// <summary>產生 32 bytes 的密碼學安全隨機值，以 Base64Url 表示（43 字元，可直接放在網址）</summary>
        public static string GenerateCode()
        {
            byte[] bytes = new byte[32];
            using (var rng = RandomNumberGenerator.Create())
            {
                rng.GetBytes(bytes);
            }
            return Convert.ToBase64String(bytes).TrimEnd('=').Replace('+', '-').Replace('/', '_');
        }

        /// <summary>SHA256(code) 小寫16進位；保管箱只存這個值，不存 code 原文</summary>
        public static string Hash(string code)
        {
            using (var sha = SHA256.Create())
            {
                byte[] hash = sha.ComputeHash(Encoding.UTF8.GetBytes(code ?? string.Empty));
                return BitConverter.ToString(hash).Replace("-", "").ToLowerInvariant();
            }
        }
    }
}
```

2. 新增 PCBRepairNavi/Controllers/SsoBridgeController.cs
``` csharp
using PCBRepairNavi.Helpers;
using PCBRepairNavi.Models.Sso;
using PCBRepairNavi.Repository;
using PCBRepairNavi.Services;
using PCBRepairNavi.Services.Interfaces;
using System;
using System.Linq;
using System.Web;
using System.Web.Configuration;
using System.Web.Mvc;
using System.Web.Security;

namespace PCBRepairNavi.Controllers
{
    /// <summary>
    /// SSO Bridge：Authorization Server 把瀏覽器導來這裡，由 PNP 確認使用者的登入狀態後發出一次性 bridgeCode
    /// （OAuth repo docs/OAuth2.1-MCP-AuthServer-Design.md 第4.1節；Handoff-ResourceServer.md 第8節）。
    /// 刻意繼承 Controller 而非 BaseController：BaseController.OnAuthorization 另含 Authority／連線數等限制，與 bridge 的需求不同。
    /// 未登入的請求由 Web.config 全站 &lt;deny users="?" /&gt; 導向 /Account/Login，不會進到這裡；
    /// 因此本端點刻意不放在 /api/ 底下（/api 允許未登入的請求）。
    /// </summary>
    public class SsoBridgeController : Controller
    {
        private const int BridgeCodeLifetimeSeconds = 60;
        private const int MaxNonceLength = 256;
        private const int MaxReturnUrlLength = 512;

        private readonly ILogService _logService;

        public SsoBridgeController(ILogService logService)
        {
            _logService = logService;
        }

        [HttpGet]
        [Route("sso/bridge")]
        public ActionResult Bridge(string return_url, string nonce)
        {
            // 含一次性 code 的轉址不可被快取
            Response.Cache.SetCacheability(HttpCacheability.NoCache);
            Response.Cache.SetNoStore();

            // 1. 參數：必填、長度上限、不可含 null byte（SECURITY.md §1.3）
            if (!SecurityUtils.IsSafeParam(return_url, MaxReturnUrlLength, allowEmpty: false) ||
                !SecurityUtils.IsSafeParam(nonce, MaxNonceLength, allowEmpty: false))
            {
                Log("Rejected. Reason=InvalidParameter");
                return PlainStatus(400, "Bad Request");
            }

            // 2. return_url 必須完全符合白名單（防止把 code 送到攻擊者的網址）。不記錄 return_url 原文，避免 log injection
            if (!IsAllowedReturnUrl(return_url))
            {
                Log("Rejected. Reason=ReturnUrlNotAllowed");
                return PlainStatus(400, "Bad Request");
            }

            // 3. 登入狀態：取 .ASPXAUTH 解出的 ticket（未登入者已被全站 deny 導向登入頁）
            var identity = User?.Identity as FormsIdentity;
            if (identity == null || !identity.IsAuthenticated)
            {
                return RedirectToLogin();
            }

            FormsAuthenticationTicket ticket = identity.Ticket;
            int tokenId = ParseTokenId(ticket.UserData);
            string siteCode = ParseUserDataValue(ticket.UserData, "siteCode=");

            try
            {
                // 與 BaseController 相同的撤銷檢查：登出後的 .ASPXAUTH 不可再取得 code（SECURITY.md §7.2）
                if (tokenId <= 0 || !MSSQLDataContext.IsTokenActive(tokenId))
                {
                    Log($"Rejected. Reason=TokenInactive User={identity.Name}");
                    FormsAuthentication.SignOut();
                    return RedirectToLogin();
                }

                IBridgeCodeStore store = ResolveStore();
                if (store == null)
                {
                    Log("Rejected. Reason=StoreNotConfigured (check BridgeCodeStore.Provider)");
                    return PlainStatus(503, "Service Unavailable");
                }

                // 4. 產生 code，只存雜湊，並綁定 nonce
                string code = BridgeCodeHelper.GenerateCode();
                var entry = new BridgeCodeEntry
                {
                    CodeHash = BridgeCodeHelper.Hash(code),
                    Nonce = nonce,
                    ExpiresAtUtc = DateTime.UtcNow.AddSeconds(BridgeCodeLifetimeSeconds),
                    UserName = identity.Name,
                    SiteCode = siteCode,
                    TokenId = tokenId,
                    TicketExpirationUtc = ticket.Expiration.ToUniversalTime(),
                };

                if (!store.Create(entry))
                {
                    Log("Rejected. Reason=StoreCreateFailed");
                    return PlainStatus(503, "Service Unavailable");
                }

                // 不記錄 code 原文（設計文件第4.2節）
                Log($"Issued. User={identity.Name} TokenId={tokenId}");

                string separator = return_url.Contains("?") ? "&" : "?";
                return Redirect(return_url + separator +
                                "bridgeCode=" + Uri.EscapeDataString(code) +
                                "&nonce=" + Uri.EscapeDataString(nonce));
            }
            catch (Exception ex)
            {
                ErrorLog.LogError(ex, "[SsoBridgeController.Bridge]");
                return PlainStatus(503, "Service Unavailable");
            }
        }

        private static bool IsAllowedReturnUrl(string returnUrl)
        {
            string configured = WebConfigurationManager.AppSettings["Sso.AllowedReturnUrls"] ?? string.Empty;
            return configured
                .Split(new[] { ';' }, StringSplitOptions.RemoveEmptyEntries)
                .Select(u => u.Trim())
                .Any(u => string.Equals(u, returnUrl, StringComparison.Ordinal));
        }

        /// <summary>存放元件依 Web.config 註冊；未註冊時回傳 null（只讓 SSO 失敗，不影響網站其他功能）</summary>
        private static IBridgeCodeStore ResolveStore()
        {
            try
            {
                return DependencyResolver.Current.GetService<IBridgeCodeStore>();
            }
            catch
            {
                return null;
            }
        }

        private ActionResult RedirectToLogin()
        {
            // 登入後由 AccountController 依 ReturnUrl 導回（受其 isValidRedirect 檢查）
            return Redirect(FormsAuthentication.LoginUrl + "?ReturnUrl=" + HttpUtility.UrlEncode(Request.RawUrl));
        }

        private static int ParseTokenId(string userData)
        {
            int tokenId;
            return int.TryParse(ParseUserDataValue(userData, "tokenId="), out tokenId) ? tokenId : 0;
        }

        /// <summary>UserData 格式為 "siteCode=xxx;tokenId=123;"（AccountController 登入時寫入）</summary>
        private static string ParseUserDataValue(string userData, string prefix)
        {
            foreach (string segment in (userData ?? string.Empty).Split(';'))
            {
                if (segment.StartsWith(prefix, StringComparison.Ordinal))
                {
                    return segment.Substring(prefix.Length);
                }
            }
            return string.Empty;
        }

        private ContentResult PlainStatus(int statusCode, string message)
        {
            Response.StatusCode = statusCode;
            Response.TrySkipIisCustomErrors = true;
            return Content(message, "text/plain");
        }

        private void Log(string message)
        {
            try
            {
                _logService.Log("[SSO][bridge] " + message);
            }
            catch
            {
                // log 失敗不可影響回應
            }
        }
    }
}
```

3. 修改 PCBRepairNavi/App_Start/UnityConfig.cs

開頭加上兩個 using：
``` csharp
using System.Web.Configuration;
using PCBRepairNavi.Services.Sso;
```

在 DependencyResolver.SetResolver(new UnityDependencyResolver(container)); 之前加入：
``` csharp
            // SSO bridgeCode 儲存（Handoff-ResourceServer.md 
            // SSO bridgeCode 儲存（Handoff-ResourceServer.md 第8.5節）：依 Web.config 切換實作，必須為單例。
            // 尚未支援的值不註冊：只有 /sso/bridge、redeem 回 503，不影響 PNP 其他功能
            string bridgeCodeStoreProvider = WebConfigurationManager.AppSettings["BridgeCodeStore.Provider"];
            if (string.Equals(bridgeCodeStoreProvider, "InMemory", System.StringComparison.OrdinalIgnoreCase))
            {
                container.RegisterType<IBridgeCodeStore, InMemoryBridgeCodeStore>(new ContainerControlledLifetimeManager());
            }
```

4. 修改 PCBRepairNavi/Web.config（第 19～45 行的 `<appSettings>` 裡，加在最後面）
``` xml
        <!-- SSO（取代 MockPnp）：bridgeCode 儲存方式與 return_url 白名單（Handoff-ResourceServer.md 第8.5節）。正式環境的白名單須填正式 Authorization Server 網址 -->
        <add key="BridgeCodeStore.Provider" value="PostgreSql" />
        <add key="Sso.AllowedReturnUrls" value="" />
```

5. 修改 PCBRepairNavi/Web.TP-CAEVM-VT01.config（`<appSettings>` 裡加兩行）
``` xml
        <add key="BridgeCodeStore.Provider" value="InMemory" xdt:Transform="SetAttributes" xdt:Locator="Match(key)" />
        <add key="Sso.AllowedReturnUrls" value="https://localhost:7280/connect/authorize/bridge-callback" xdt:Transform="SetAttributes" xdt:Locator="Match(key)" />
```

6. 新增 PCBRepairNavi.Tests/BridgeCodeHelperTests.cs
``` csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;
using PCBRepairNavi.Helpers;

using Microsoft.VisualStudio.TestTools.UnitTesting;
using PCBRepairNavi.Helpers;

namespace PCBRepairNavi.Tests
{
    [TestClass]
    public class BridgeCodeHelperTests
    {
        /// <summary>
        /// 雜湊格式必須是 SHA256 小寫16進位：bridge 存入與 redeem 查詢都用它，格式不同就永遠查不到。
        /// 對照值為 SHA256("abc") 的標準測試向量
        /// </summary>
        [TestMethod]
        public void Hash_KnownVector_IsLowercaseHex()
        {
            Assert.AreEqual("ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad", BridgeCodeHelper.Hash("abc"));
        }

        /// <summary>
        /// code 必須可直接放在網址：43 字元的 Base64Url（不含 + / =），而且每次都不同。
        /// 抓得到的錯誤：用一般 Base64（含 + / =）造成網址解析錯誤；或亂數來源固定，產生重複的 code
        /// </summary>
        [TestMethod]
        public void GenerateCode_IsUrlSafeAndUnique()
        {
            string a = BridgeCodeHelper.GenerateCode();
            string b = BridgeCodeHelper.GenerateCode();

            Assert.AreEqual(43, a.Length);
            Assert.IsFalse(a.Contains("+") || a.Contains("/") || a.Contains("="));
            Assert.AreNotEqual(a, b);
        }
    }
}
```

幾個重點說明

1. 為什麼 bridge 不放在 /api/ 底下：內部 API 需要「未登入也能進來」，所以放在 /api/。bridge 正好相反，它需要使用者已登入，所以放在 /api/ 以外，讓全站 <deny users="?" /> 自動把未登入的人導向登入頁。路徑 /sso/bridge 和 MockPnp 相同，切換時 Authorization Server 只要改網址。
2. return_url 白名單是最重要的防護：bridgeCode 等於「這個人的身分證明」。如果 return_url 能被任意指定，攻擊者就能做一個連結，讓已登入 PNP 的人點下去後，把 code 送到攻擊者的網站。所以必須逐字比對白名單（交接文件第 8.4 節「比照 isValidRedirect 精神但更嚴格」）。
3. 白名單只放在測試機的 transform：Web.config 的預設值是空字串，任何 return_url 都會被拒絕。正式環境要另外設定正式的 Authorization Server 網址。測試機的白名單是 https://localhost:7280/...，因為瀏覽器在你的電腦上，localhost 指的就是你電腦上的 Authorization Server。
4. 撤銷檢查和 BaseController 相同：從 ticket 的 UserData 取出 tokenId，再用 IsTokenActive 確認。登出後的 .ASPXAUTH 被重播時，也拿不到 code。和 BaseController 不同的是，tokenId 為 0（舊版的 ticket）時一律拒絕，因為之後 token-status 需要用到這個 tokenId。
5. 只存雜湊：保管箱裡是 SHA256(code)，code 原文只出現在轉址網址裡。log 也只記錄 User 和 TokenId，不記錄 code，也不記錄 return_url 原文（避免 log injection）。
6. 不快取：含有一次性 code 的轉址回應設成 no-store，避免被瀏覽器或 proxy 快取。
7. 用 DependencyResolver 取保管箱，而不是建構子注入：如果用建構子注入，而保管箱沒有註冊，Unity 會在建立 Controller 時就失敗，變成 HTML 的 500 錯誤頁。改成在程式裡取，取不到就回 503 並記錄原因，比較好查。

測試步驟

1. 本機：建置，執行全部測試。新增的 BridgeCodeHelperTests 2 個加上原本的 16 個，共 18 個。
2. 用 tp-caevm-vt01(TEST) 發行到 /PNP（發行前先用修正後的指令確認密鑰檔 XML OK）。
3. 瀏覽器：先登入測試機的 PNP，在同一個瀏覽器依序開啟：

#: 1
網址: https://tp-caevm-vt01.corpnet.asus/PNP/sso/bridge?return_url=https%3A%2F%2Flocalhost%3A7280%2Fconnect%2Fauthorize%2Fbridge-callback&nonce=test123
驗證什麼: 已登入時會發 code 並導回 return_url

結果：
302導頁到
https://localhost:7280/connect/authorize/bridge-callback?bridgeCode=9NpqBscUUP8d5ofNcti9t5hzBp-ZVycy6WHAkWpOyxU&nonce=test123
但因為nonce為測試用的test123，db找不到這筆pending資料，而回應[無效或已過期的 nonce。]
{% asset_image test_result_1.jpg test_result_1 %}
────────────────────────────────────────
#: 2
網址: 同 #1，但 return_url=https%3A%2F%2Fevil.example%2Fcb
驗證什麼: 白名單外的網址會被拒絕

結果：不會302導頁，直接回應Bad Request
────────────────────────────────────────
#: 3
網址: https://tp-caevm-vt01.corpnet.asus/PNP/sso/bridge?return_url=https%3A%2F%2Flocalhost%3A7280%2Fconnect%2Fauthorize%2Fbridge-callback（沒有
  nonce）
驗證什麼: 參數驗證

結果：不會302導頁，直接回應Bad Request
────────────────────────────────────────
#: 4
網址: 開一個無痕視窗（沒有登入），開啟 #1 的網址
驗證什麼: 未登入時會被導向登入頁；登入後會被導到哪裡（觀察既有行為）

結果：302導頁回PNP登入頁面
{% asset_image test_result_4.jpg test_result_4 %}
────────────────────────────────────────

請執行後確認

- [ ] 18 個測試全部通過
- [ ] 部署後，PNP 既有頁面正常
- [ ] #1：網址列最後變成 https://localhost:7280/connect/authorize/bridge-callback?bridgeCode=<43 字元>&nonce=test123。Authorization Server 有沒有開都沒關係：有開的話會顯示 400（它不認得 test123 這個 nonce），沒開的話會顯示「無法連線」。只要網址列出現 bridgeCode= 就算成功
- [ ] #2、#3：顯示 Bad Request（400）
- [ ] #4：被導向 PNP 登入頁，網址裡有 ReturnUrl=。請告訴我登入後停在哪一頁：是回到 bridge 並轉到 localhost:7280，還是停在 PNP 首頁？這會決定「未登入的使用者」的體驗要不要另外處理
- [ ] 回報時，請把 bridgeCode= 後面的值遮掉
#
#
#
---
## POST /api/internal/sso/redeem

這一步在做什麼

OAuth Server 拿到 bridgeCode 後，會用伺服器呼叫這支 API：「這個 code 是誰的？」PNP 從保管箱取出並作廢這個 code，比對 nonce 後，回傳使用者身分。對照 docs/MCP-EndToEnd-Flow.md，這是流程 ⑧。

我比對了 MockPnp 的實作（OAuth.MockPnp/Program.cs:63-103）和 Authorization Server 的接收端（IdentityProviderClient.cs:133 的 RedeemResult(string UserName, string SiteCode, int TokenId, long TicketExpiration)），PNP 的回應格式要和它們完全一致。

這一步先單獨測試 redeem：手動從 bridge 拿一個 code，在 60 秒內用 PowerShell 腳本兌換。整條流程（讓 OAuth Server 改指向 PNP）放在下一步。

修改 PCBRepairNavi/Controllers/InternalSsoApiController.cs（整個檔案換掉）

主要改了三處：

- 新增 Redeem action
- Log 改成帶端點名稱
- 新增 ResolveStore

TokenStatus 的邏輯沒有變。
``` csharp
using Newtonsoft.Json;
using PCBRepairNavi.Filters;
using PCBRepairNavi.Helpers;
using PCBRepairNavi.Models.Sso;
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
    /// 路徑與格式須與 OAuth.MockPnp 完全相同，切換時 Authorization Server 只需修改註冊檔網址。
    /// </summary>
    [RoutePrefix("api/internal/sso")]
    [InternalApiHmac("InternalApi.SsoHmacSecret")]
    public class InternalSsoApiController : Controller
    {
        private const int MaxCodeLength = 256;
        private const int MaxNonceLength = 256;

        private readonly ILogService _logService;

        public InternalSsoApiController(ILogService logService)
        {
            _logService = logService;
        }

        /// <summary>
        /// 兌換 bridgeCode：取出並作廢，比對 nonce 後回傳使用者身分（流程 ⑧）
        /// </summary>
        [HttpPost]
        [Route("redeem")]
        public ActionResult Redeem()
        {
            RedeemRequest req = null;
            try
            {
                string body = HttpContext.Items[InternalApiHmacAttribute.RawBodyItemKey] as string;
                req = JsonConvert.DeserializeObject<RedeemRequest>(body);
            }
            catch (Exception)
            {
                req = null;   // JSON 格式錯誤 → 400
            }

            if (req == null ||
                !SecurityUtils.IsSafeParam(req.Code, MaxCodeLength, allowEmpty: false) ||
                !SecurityUtils.IsSafeParam(req.Nonce, MaxNonceLength, allowEmpty: false))
            {
                Log("redeem", "Rejected. Reason=InvalidParameter");
                return JsonStatus(400, new { message = "Bad Request" });
            }

            IBridgeCodeStore store = ResolveStore();
            if (store == null)
            {
                Log("redeem", "Rejected. Reason=StoreNotConfigured (check BridgeCodeStore.Provider)");
                return JsonStatus(503, new { message = "Service Unavailable" });
            }

            BridgeCodeEntry entry;
            try
            {
                // 取出即作廢：之後的 nonce 比對不論通過與否，這個 code 都不能再用（與 MockPnp 相同）
                entry = store.TryRedeem(BridgeCodeHelper.Hash(req.Code), DateTime.UtcNow);
            }
            catch (Exception ex)
            {
                ErrorLog.LogError(ex, "[InternalSsoApiController.Redeem]");
                return JsonStatus(503, new { message = "Service Unavailable" });
            }

            if (entry == null)
            {
                Log("redeem", "Rejected. Reason=CodeNotFoundUsedOrExpired");
                return JsonStatus(400, new { message = "Bad Request" });
            }

            // code 必須是為這個 nonce 發的：防止別人的 code 被接到這個登入流程上（login CSRF）
            if (!string.Equals(entry.Nonce, req.Nonce, StringComparison.Ordinal))
            {
                Log("redeem", $"Rejected. Reason=NonceMismatch User={entry.UserName}");
                return JsonStatus(400, new { message = "Bad Request" });
            }

            Log("redeem", $"Succeeded. User={entry.UserName} TokenId={entry.TokenId}");

            // 欄位名稱與型別須符合 Authorization Server 的 RedeemResult(string UserName, string SiteCode, int TokenId, long TicketExpiration)
            long ticketExpiration = new DateTimeOffset(DateTime.SpecifyKind(entry.TicketExpirationUtc, DateTimeKind.Utc)).ToUnixTimeSeconds();
            return JsonStatus(200, new
            {
                userName = entry.UserName,
                siteCode = entry.SiteCode,
                tokenId = entry.TokenId,
                ticketExpiration,
            });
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
                Log("token-status", "TokenId=- Result=BadRequest");
                return JsonStatus(400, new { message = "Bad Request" });
            }

            try
            {
                bool active = MSSQLDataContext.IsTokenActive(req.TokenId.Value);
                Log("token-status", $"TokenId={req.TokenId.Value} Active={active}");
                return JsonStatus(200, new { active });
            }
            catch (Exception ex)
            {
                ErrorLog.LogError(ex, "[InternalSsoApiController.TokenStatus]");
                Log("token-status", $"TokenId={req.TokenId.Value} Result=Error");
                // 查不到狀態時不可回 active=true；回非 200，Authorization Server 會拒絕 refresh（fail-closed）
                return JsonStatus(503, new { message = "Service Unavailable" });
            }
        }

        /// <summary>存放元件依 Web.config 註冊；未註冊時回傳 null（只讓 SSO 失敗，不影響網站其他功能）</summary>
        private static IBridgeCodeStore ResolveStore()
        {
            try
            {
                return DependencyResolver.Current.GetService<IBridgeCodeStore>();
            }
            catch
            {
                return null;
            }
        }

        private ContentResult JsonStatus(int statusCode, object payload)
        {
            Response.StatusCode = statusCode;
            Response.TrySkipIisCustomErrors = true;
            return Content(JsonConvert.SerializeObject(payload), "application/json", Encoding.UTF8);
        }

        private void Log(string endpoint, string message)
        {
            try
            {
                _logService.Log("[InternalApi][sso." + endpoint + "] " + message);
            }
            catch
            {
                // log 失敗不可影響回應
            }
        }

        private class RedeemRequest
        {
            public string Code { get; set; }
            public string Nonce { get; set; }
        }

        private class TokenStatusRequest
        {
            public int? TokenId { get; set; }
        }
    }
}
```

幾個重點說明

1. 和 MockPnp 一模一樣的判斷順序：驗章 → 參數 → 取出並作廢 → 比對 nonce。差別在於：MockPnp 會回傳中文的錯誤原因，PNP 一律只回 {"message":"Bad Request"}（SECURITY.md §2.3、交接文件第 8.4 節），詳細原因（CodeNotFoundUsedOrExpired、NonceMismatch）只寫進 log。OAuth Server 只看狀態碼，所以不受影響。
2. 為什麼要比對 nonce：bridgeCode 是發給「某一次登入流程」的。如果攻擊者把自己拿到的 code 塞進受害者的登入流程，受害者就會以攻擊者的身分登入（login CSRF）。nonce 把 code 綁定在發出它的那次流程上。
3. nonce 不符時，code 也已經作廢：因為 TryRedeem 先取出，才比對 nonce。這是刻意的，和 MockPnp 一致：可疑的兌換請求出現時，就讓那個 code 失效，不給第二次機會。
4. ticketExpiration 用 Unix 秒數：設計文件第 4.4 節的格式。Authorization Server 用它設定 refresh_token 的絕對上限，所以 PNP 的 12 小時登入到期後，就無法再換新 token。
5. 回應用小寫欄位名稱：userName、siteCode、tokenId、ticketExpiration。Authorization Server 用 JsonSerializerOptions.Web 解析，不分大小寫，但和 MockPnp 一致比較好對照。
6. 和 bridge 用同一個保管箱：ResolveStore() 取到的是 Unity 註冊的同一個單例。bridge 存進去的 code，redeem 才查得到。這就是 ContainerControlledLifetimeManager 的作用。
7. 重複的 helper：ResolveStore、JsonStatus 現在在兩三個 Controller 裡都有。功能完成後，可以再抽成共用的基底類別，這一步先不改。

測試步驟

用 tp-caevm-vt01 發行到 /PNP（發行前確認 XML OK）。

準備（PowerShell，先不要按 Enter 執行兌換）：
``` bash
cd D:\Homer\Test
$base = 'https://tp-caevm-vt01.corpnet.asus/PNP/'
```
<span style="color: red">先確認 $env:PNP_SSO_HMAC_SECRET 和檔案一致（上一次的比對指令，要印出 True）</span>

取得 code：在已登入 PNP 的瀏覽器開啟（nonce 改成 redeem001）：

https://tp-caevm-vt01.corpnet.asus/PNP/sso/bridge?return_url=https%3A%2F%2Flocalhost%3A7280%2Fconnect%2Fauthorize%2Fbridge-callback&nonce=redeem001

從網址列複製 bridgeCode= 後面的值，60 秒內依序執行：
``` bash
$code = '<剛複製的 bridgeCode>'
```

| # | 指令 | 驗證什麼 |
|:---:|---|---|
| 1 | `.\Invoke-PnpInternalApi.ps1 -BaseUrl $base -RelativePath 'api/internal/sso/redeem' -Secret $env:PNP_SSO_HMAC_SECRET -Body ('{"code":"' + $code + '","nonce":"redeem001"}')` | 正確的 code 和 nonce 換得到身分；bridge 和 redeem 共用同一個保管箱 |
| 2 | 再執行一次 #1 | 單次使用：同一個 code 不能兌換兩次 |
| 3 | 重新從 bridge 取一個新 code（nonce=redeem002），但兌換時送 `"nonce":"wrong"` | nonce 不符會被拒絕 |
| 4 | 再從 bridge 取一個新 code，等超過 60 秒後才兌換 | 過期會被拒絕 |

請執行後確認

- [ ] 部署後，PNP 既有頁面正常
- [ ] #1：200，{"userName":"<你的帳號>","siteCode":"...","tokenId":<數字>,"ticketExpiration":<Unix 秒數>}。userName 應該是你登入 PNP 的帳號
{% asset_image test_result_2_1.jpg test_result_2_1 %}
- [ ] #2：400
{% asset_image test_result_2_2.jpg test_result_2_2 %}
- [ ] #3：400
{% asset_image test_result_2_3.jpg test_result_2_3 %}
- [ ] #4：400
{% asset_image test_result_2_4.jpg test_result_2_4 %}
- [ ] 另外，用 #1 拿到的 tokenId 跑一次 token-status，應該回 {"active":true}。這也是第一次驗證 token-status 回 true 的情況
{% asset_image test_result_2_5.jpg test_result_2_5 %}
- [ ] 一併回覆：上一步 #4 登入後停在哪一頁
- [ ] 回報時，請把 bridgeCode 的值遮掉
#
#
#
---
到目前為止：
redeem 全部通過，而且 token-status 第一次回了 active: true。到這裡，PNP 已經完整實作 MockPnp 的三個端點：

| 端點 | 狀態 |
|---|---|
| `GET /sso/bridge` | ✅ 確認登入、發 code、return_url 白名單 |
| `POST /api/internal/sso/redeem` | ✅ 兌換身分、單次使用、nonce 比對、過期 |
| `POST /api/internal/sso/token-status` | ✅ active: true／false |
#
#
#
---
## 讓 Authorization Server 改用 PNP，跑完整流程

這一步在做什麼

到目前為止，PNP 的三個端點都是用腳本個別測試的。這一步把 Authorization Server 的身分來源從 MockPnp 切換到測試機的 PNP，再用 Claude Code 跑一次真正的端到端流程：

Claude Code → Authorization Server → PNP /sso/bridge（你的真實登入）→ PNP redeem
           → access_token（sub = 你的 PNP 帳號）→ MCP Server → PNP ecn-rcn → UCS

Authorization Server 不用改任何程式，只換註冊資料裡的三個網址。這也正好驗證交接文件第 8.6 節的承諾：「只要規格一致，Authorization Server 不需要修改任何程式」。

1. OAuth repo：新增 OAuth.AuthorizationServer/registration.PnpTest.json
不修改 registration.Development.json：OAuth repo 的自動化測試（AuthServerFactory.cs:74）會載入它，而且必須繼續指向 MockPnp。
把 registration.Development.json 整份複製成 registration.PnpTest.json，然後只改 identityProviders 裡的三個網址：
``` json
  "identityProviders": [
    {
      "providerId": "pnp",
      "mode": "Bridge",
      "bridgeUrl": "https://tp-caevm-vt01.corpnet.asus/PNP/sso/bridge",
      "redeemApiUrl": "https://tp-caevm-vt01.corpnet.asus/PNP/api/internal/sso/redeem",
      "revocationCheckApiUrl": "https://tp-caevm-vt01.corpnet.asus/PNP/api/internal/sso/token-status",
      "hmacSecretRef": "IdentityProviders:Pnp:HmacSecret"
    }
  ],
```
scopes、clients 維持和 registration.Development.json 相同。

2. 然後重新啟動 Authorization Server（OpenIddict 會快取設定，交接文件第 7 節）。這一步不需要啟動 MockPnp。
<span style="color: red;">預設使用的註冊檔是registration.Development.json</span>。要在下一步驟，把註冊檔更換掉。

3. 套用到開發資料庫。
``` bash
cd D:\Homer\Project\OAuth
dotnet run --project OAuth.Registration -- OAuth.AuthorizationServer\registration.PnpTest.json
```
之後要切回 MockPnp：用 registration.Development.json 再執行一次註冊工具，然後重新啟動 Authorization Server。

4. Claude Code：清掉舊的登入，重新登入xd
舊的 access_token 是 MockPnp 時代發的（sub = test\mockuser），要先清掉：
- 1. 確認預設瀏覽器已經登入測試機的 PNP（已知限制：沒登入的話，登入後會停在 PNP 首頁，要再按一次 Authenticate）。
- 2. 在 D:\Homer\Test\mcp 設定好 NODE_EXTRA_CA_CERTS，啟動 claude。
- 3. /mcp → pnp-mcp → 選擇清除驗證（Clear authentication），再 Authenticate。

幾個重點說明
1. 為什麼另建一個註冊檔：交接文件第 6 節第 12 步也提過這個做法。registration.Development.json 被 OAuth repo 的自動化測試使用，改掉它會讓測試改連測試機。分成兩個檔案，就能「用哪個檔案執行註冊工具，Authorization Server 就用哪個身分來源」，切換和還原都只要一行指令。
2. 密鑰不用改：Authorization Server 的 IdentityProviders:Pnp:HmacSecret 就是密鑰 B，PNP 的 InternalApi.SsoHmacSecret 也是同一個值（上次輪替時已確認一致）。
3. return_url 白名單已經設定好：測試機的 Sso.AllowedReturnUrls 是 https://localhost:7280/connect/authorize/bridge-callback，就是 Authorization Server 送出的 return_url。
4. 這次的 sub 會是真實帳號：access_token 的 sub 會從 test\mockuser 變成你的 PNP 帳號（例如 ucs\...）。MCP Server 呼叫 ecn-rcn 時，PNP 稽核 log 的 User= 也會是你的帳號，代表身分從 PNP 登入一路傳到了 PNP 的資料存取。
5. 登出連動：refresh_token 換新時，Authorization Server 會呼叫 PNP 的 token-status。你在 PNP 登出後，access_token 過期（30 分鐘）時就無法再換新，必須重新登入。這驗證了設計文件第 4.3 節的撤銷連動。

測試步驟
| # | 操作 | 驗證什麼 |
|:---:|---|---|
| 1 | 執行註冊工具（`registration.PnpTest.json`） | 設定寫入成功，回傳碼 0 |
| 2 | Claude Code 清除驗證後重新 Authenticate | 流程 ⑤～⑫ 全程經過真正的 PNP：bridge 讀到你的登入、redeem 換回身分 |
| 3 | 輸入「請呼叫 pnp-mcp 的 ping 工具」，再輸入「請查詢料號 60NR0BV0-MB5010 的 ECN/RCN 資料」 | sub 是你的 PNP 帳號；完整資料路徑仍然正常 |
| 4 | （選做）在 PNP 登出，等 access_token 過期（30 分鐘）後，在 Claude Code 再查詢一次 | 登出連動：refresh 會被拒絕，Claude Code 要求重新驗證 |


請執行後確認
- [v] #1：註冊工具顯示「更新身分來源 pnp」之類的訊息，回傳碼 0
{% asset_image call_registration.jpg call_registration %}
- [v] #2：/mcp 顯示 pnp-mcp 已連線。Authorization Server 主控台沒有呼叫 localhost:16888 的紀錄
claude code第一次呼叫/connect/authorize後。會轉址到pnp的登入頁面。登入pnp後(取得authenticate code)，再重新於claude code進行一次authenticate。
{% asset_image mcp_authenticate.jpg mcp_authenticate %}
- [v] #3：ping 回傳 user=<你的 PNP 帳號>（不是 test\mockuser）；ECN/RCN 查得到 4 筆資料
{% asset_image mcp_test.jpg mcp_test %}
- [v] #4（如果有做）：PNP 登出約 30 分鐘後再查詢，Claude Code 要求重新驗證
{% asset_image ping_fail.jpg ping_fail %}
- [ ] 如果 #2 卡住，請告訴我瀏覽器停在哪個網址（遮掉 code、bridgeCode、state、nonce 的值），以及 Authorization Server 主控台在那個時間點的訊息
