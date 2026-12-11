---
title: 建立OAuth Server with OpenIddict(12)
date: 2026-12-04 14:32:12
p@ssword: 7533967
categories:
  - 後端開發
tags:
  - OAuth
  - OpenIddict
---
##### 接續上一篇...
- OAuth repo：開發環境的註冊檔改成可設定
- PNP 登入成功後直接回到 /sso/bridge
- /sso/bridge 發出 code 後顯示「PNP Login Successful」提示頁
- PostgreSQL 版 bridgeCode 存放實作
- bridgeCode 定期清除（比照 OAuth 的 PendingAuthorizeRequestCleanupService）
<!-- more -->
#
#
#
---
## OAuth repo：開發環境的註冊檔改成可設定
這一步在做什麼

把 SeedDataAsync 寫死的 registration.Development.json，改成從設定 Registration:SeedFile 讀取，預設值不變。再新增一個 launch profile https-pnp，用環境變數指定 registration.PnpTest.json：

| 啟動指令 | 身分來源 |
|---|---|
| `dotnet run --launch-profile https` | MockPnp（和現在一樣） |
| `dotnet run --launch-profile https-pnp` | 測試機 PNP |

1. 修改 OAuth.AuthorizationServer/Program.cs 的 SeedDataAsync（整個方法換掉）
``` csharp
/// <summary>
/// 初始化資料，包括 OpenIddict Scope、MCP Client 以及身分提供者
/// </summary>
static async Task SeedDataAsync(WebApplication app)
{
    // 開發環境的預設資料：與正式環境使用同一套註冊邏輯（設計文件第9.2節）。
    // 預設 registration.Development.json（身分來源為 MockPnp）；可用設定 Registration:SeedFile 切換，
    // 例如 launch profile "https-pnp" 指定 registration.PnpTest.json（身分來源為測試機 PNP）。
    // 只取檔名，固定從專案目錄讀取，避免設定值指向其他位置
    var fileName = Path.GetFileName(app.Configuration["Registration:SeedFile"] ?? "registration.Development.json");
    var path = Path.Combine(app.Environment.ContentRootPath, fileName);
    if (!File.Exists(path))
    {
        throw new InvalidOperationException($"找不到註冊檔 {fileName}（設定 Registration:SeedFile）");
    }

    var manifest = RegistrationManifest.Load(path);

    var errors = RegistrationValidator.Validate(manifest);
    if (errors.Count > 0)
    {
        throw new InvalidOperationException($"{fileName} 驗證失敗：{string.Join("；", errors)}");
    }

    //program.cs沒有建構子  無法透過建構子注入。直接向DI容器要，取得RegistrationService
    using var scope = app.Services.CreateScope();
    var results = await scope.ServiceProvider.GetRequiredService<RegistrationService>().ApplyAsync(manifest);

    app.Logger.LogInformation("Development seed applied from {SeedFile}. {Results}", fileName, string.Join("、", results));
}
```

2. 修改 OAuth.AuthorizationServer/Properties/launchSettings.json
在 "https": { ... } 後面加一個 profile（注意前一個 profile 結尾要加逗號）：
``` json
    "https-pnp": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": false,
      "applicationUrl": "https://localhost:7280;http://localhost:5271",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development",
        "Registration__SeedFile": "registration.PnpTest.json"
      }
    }
```

幾個重點說明
1. 預設值不變：沒有設定 Registration:SeedFile 時，仍然讀 registration.Development.json。所以原本的 https、http profile、OAuth repo 的自動化測試，行為都和現在完全一樣。
2. 環境變數用 __ 表示階層：Registration__SeedFile 會對應到設定的 Registration:SeedFile（交接文件第 7 節：「設定 key 用 : 表示階層，環境變數用 __」）。
3. Path.GetFileName：只取檔名，固定從專案目錄讀取。就算設定值被寫成 ..\..\其他檔案，也只會讀專案目錄裡同名的檔案。這只在開發環境執行，但還是加上這層保護。
4. 找不到檔案就啟動失敗：拼錯檔名時，啟動就報錯，並寫出是哪個設定，不會默默用錯的身分來源。
5. log 記錄使用的檔案：啟動時會印出 Development seed applied from registration.PnpTest.json，一眼就知道目前用的是哪個身分來源。
6. 不需要另外執行註冊工具：開發環境的切換，全部交給 launch profile。註冊工具（OAuth.Registration）仍然保留給正式環境使用（附錄 B.4）。
7. 也可以用命令列指定：dotnet run --launch-profile https -- --Registration:SeedFile=registration.PnpTest.json。但用 profile 比較不容易打錯。

測試步驟
| # | 操作 | 驗證什麼 |
|:---:|---|---|
| 1 | OAuth repo：`dotnet test` | 預設行為沒變，自動化測試不受影響 |
| 2 | `dotnet run --launch-profile https-pnp` 啟動 Authorization Server | 主控台出現 `Development seed applied from registration.PnpTest.json` |
| 3 | Claude Code（`D:\Homer\Test\mcp`）：`/mcp` → `pnp-mcp` → 清除驗證 → Authenticate，然後呼叫 ping 和 ECN/RCN | 這就是上一步「以 PNP 取代 MockPnp」的完整流程：瀏覽器會被導到 `https://tp-caevm-vt01.corpnet.asus/PNP/sso/bridge`，ping 顯示你的 PNP 帳號 |
| 4 | 停止後改用 `dotnet run --launch-profile https` 啟動（同時啟動 MockPnp），在 Claude Code 再清除驗證、重新登入 | 切回 MockPnp：ping 顯示 `test\mockuser` |


請執行後確認
- [ ] #1：dotnet test 全部通過
- [ ] #2：主控台顯示 from registration.PnpTest.json
- [ ] #3：瀏覽器經過的是 PNP 的 bridge（不是 localhost:16888）；ping 回傳你的 PNP 帳號；ECN/RCN 查得到資料
- [ ] #4：切回後，ping 回傳 test\mockuser
- [ ] 如果 #3 卡住，請告訴我瀏覽器停在哪個網址（遮掉 code、bridgeCode、state、nonce 的值），以及 Authorization Server 主控台在那個時間點的訊息
#
#
#
---
## PNP 登入成功後直接回到 /sso/bridge

這一步在做什麼

<span style="color: red">目前PNP通過驗證登入後，會導頁至PNP首頁，這步驟我們判斷Query String的return_url</span>：當使用者是從 SSO bridge 被導來登入的，登入成功後直接回到 bridge 完成 OAuth 流程，不用回 Claude Code 再按一次 Authenticate。其他所有登入情境（直接登入、點圖網址等）行為完全不變。

對於超連結內容的ReturnUrl跟return_url的差異可以參考：
[一個登入網址，兩個 ReturnUrl：ASP.NET Forms 驗證遇上 OAuth SSO](https://19kiko88.github.io/2026/12/07/%E4%B8%80%E5%80%8B%E7%99%BB%E5%85%A5%E7%B6%B2%E5%9D%80%EF%BC%8C%E5%85%A9%E5%80%8B-ReturnUrl%EF%BC%9AASP-NET-Forms-%E9%A9%97%E8%AD%89%E9%81%87%E4%B8%8A-OAuth-SSO/#more)
{% asset_image return_url.jpg return_url%}

1. 新增 PCBRepairNavi/Helpers/SsoBridgeRedirectHelper.cs
``` csharp
using System;
using System.Collections.Generic;
using System.Text.RegularExpressions;

namespace PCBRepairNavi.Helpers
{
    /// <summary>
    /// 登入成功後，若原本要前往的是 SSO bridge（MCP／OAuth 登入流程），直接導回 bridge，不經過首頁。
    /// 不轉送原始 returnUrl：路徑必須正好是 /sso/bridge，query string 以白名單重組（SECURITY.md §16.2），
    /// 導向網址由後端組成；return_url 是否允許，由 SsoBridgeController 的白名單再檢查一次
    /// </summary>
    public static class SsoBridgeRedirectHelper
    {
        private static readonly Dictionary<string, Regex> BridgeQueryRules = new Dictionary<string, Regex>(StringComparer.Ordinal)
        {
            // 只允許 https 的絕對網址，不可含 query、fragment、空白
            { "return_url", new Regex(@"^https://[A-Za-z0-9.\-]+(:[0-9]{1,5})?(/[A-Za-z0-9._~\-]*)*$", RegexOptions.Compiled) },
            // Authorization Server 產生的 nonce 為 Base64Url
            { "nonce", new Regex(@"^[A-Za-z0-9_\-]{1,256}$", RegexOptions.Compiled) },
        };

        /// <param name="returnUrl">已通過 AccountController isValidRedirect 檢查的站內相對網址</param>
        /// <param name="applicationPath">Request.ApplicationPath，例如 "/PNP" 或 "/"</param>
        /// <param name="redirectUrl">重組後的 bridge 網址；不是 bridge 或格式不符時為 null</param>
        public static bool TryBuild(string returnUrl, string applicationPath, out string redirectUrl)
        {
            redirectUrl = null;
            if (string.IsNullOrEmpty(returnUrl))
            {
                return false;
            }

            int queryStart = returnUrl.IndexOf('?');
            if (queryStart < 0)
            {
                return false;
            }

            string bridgePath = (applicationPath ?? "/").TrimEnd('/') + "/sso/bridge";
            string path = returnUrl.Substring(0, queryStart);
            // IIS 路徑不分大小寫（測試機應用程式可能是 /PNP 或 /Pnp）
            if (!string.Equals(path, bridgePath, StringComparison.OrdinalIgnoreCase))
            {
                return false;
            }

            if (!SecurityUtils.TryBuildWhitelistedQuery(returnUrl.Substring(queryStart + 1), BridgeQueryRules, out string safeQuery))
            {
                return false;
            }

            redirectUrl = bridgePath + "?" + safeQuery;
            return true;
        }
    }
}
```

2. 修改 PCBRepairNavi/Controllers/AccountController.cs
在第 995 行 // ✅ 使用 RedirectToAction 固定導向... 之前插入：
``` csharp
                    // SSO bridge（MCP／OAuth 登入流程）：從 /sso/bridge 被導來登入時，登入成功後直接回到 bridge，不經過首頁。
                    // 不轉送原始 returnUrl：僅限 /sso/bridge，且 query string 以白名單重組（見 SsoBridgeRedirectHelper）
                    if (isValidRedirect && SsoBridgeRedirectHelper.TryBuild(returnUrl, Request.ApplicationPath, out string ssoBridgeUrl))
                    {
                        return Redirect(ssoBridgeUrl);
                    }
```
檔案開頭如果沒有 using PCBRepairNavi.Helpers;，要加上。

3. 新增 PCBRepairNavi.Tests/SsoBridgeRedirectHelperTests.cs
``` csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;
using PCBRepairNavi.Helpers;

namespace PCBRepairNavi.Tests
{
    /// <summary>
    /// 登入後導回 SSO bridge 的例外規則：只有 /sso/bridge 會被導回，而且網址由後端重組。
    /// 輸入為 Request.QueryString["ReturnUrl"] 解碼一次後的值（return_url 仍是編碼狀態）
    /// </summary>
    [TestClass]
    public class SsoBridgeRedirectHelperTests
    {
        private const string AppPath = "/PNP";
        private const string BridgeReturnUrl =
            "/PNP/sso/bridge?return_url=https%3a%2f%2flocalhost%3a7280%2fconnect%2fauthorize%2fbridge-callback&nonce=Abc-123_xyz";

        /// <summary>正常情境：bridge 的網址會被重組並導回（參數重新編碼）</summary>
        [TestMethod]
        public void TryBuild_BridgeUrl_ReturnsRebuiltUrl()
        {
            Assert.IsTrue(SsoBridgeRedirectHelper.TryBuild(BridgeReturnUrl, AppPath, out string url));
            Assert.AreEqual(
                "/PNP/sso/bridge?return_url=https%3A%2F%2Flocalhost%3A7280%2Fconnect%2Fauthorize%2Fbridge-callback&nonce=Abc-123_xyz",
                url);
        }

        /// <summary>其他頁面（例如點圖網址）不受影響，維持原本「導到首頁」的行為</summary>
        [TestMethod]
        public void TryBuild_OtherPath_ReturnsFalse()
        {
            Assert.IsFalse(SsoBridgeRedirectHelper.TryBuild("/PNP/Viewer/PCBNew/123?x=1", AppPath, out _));
        }

        /// <summary>夾帶額外參數（參數注入）時拒絕，不會原樣轉送</summary>
        [TestMethod]
        public void TryBuild_ExtraParameter_ReturnsFalse()
        {
            Assert.IsFalse(SsoBridgeRedirectHelper.TryBuild(BridgeReturnUrl + "&evil=1", AppPath, out _));
        }

        /// <summary>return_url 不是 https 絕對網址（例如 javascript:）時拒絕</summary>
        [TestMethod]
        public void TryBuild_InvalidReturnUrl_ReturnsFalse()
        {
            Assert.IsFalse(SsoBridgeRedirectHelper.TryBuild(
                "/PNP/sso/bridge?return_url=javascript%3aalert(1)&nonce=abc", AppPath, out _));
        }
    }
}
```

幾個重點說明
1. 影響範圍很小：AccountController 只在「登入成功、isValidRedirect 通過，而且 returnUrl 正好是 /sso/bridge」時才進入新的分支。其他情況直接跳過，回到原本的 RedirectToAction("Index", "Home", ...)。Session Fixation 防護（Session.Abandon()）和 ticket 寫入都在這段之前完成，完全沒有動到。
2. 沒有破壞「切斷 QueryString 污染鏈」：導向的網址是後端重組的：路徑固定、參數只有兩個、各自通過 Regex、重新編碼。就算有人構造 /PNP/sso/bridge?return_url=...&evil=...，也會被拒絕並維持原本的行為。
3. 雙重保護：這裡的 Regex 只檢查 return_url 的「形狀」（https 絕對網址）。是否真的允許，由 SsoBridgeController 的白名單逐字比對。所以即使這裡放行一個 https 網址，不在白名單內也拿不到 code。
4. 不是開放轉址漏洞：使用者只會被導到本站的 /sso/bridge，不會被導到外部網站。
5. 為什麼不直接比對完整的 bridge 網址：nonce 每次都不同，只能比對路徑和參數格式。
6. 路徑不分大小寫：之前 500 錯誤頁顯示的應用程式名稱是 /Pnp，而 IIS 應用程式名稱是 PNP，所以用 OrdinalIgnoreCase 比對。
7. 可以單元測試：邏輯放在 helper，AccountController 本身無法在本機測試（沒有本機 PNP），但規則可以先在本機驗證。


測試步驟
| # | 操作 | 驗證什麼 |
|:---:|---|---|
| 1 | 本機建置，執行全部測試 | 新增 4 個測試，PCBRepairNavi.Tests 共 19 個；確認規則正確 |
| 2 | 用 `tp-caevm-vt01(TEST)` 發行到 `/PNP` | — |
| 3 | 瀏覽器登出 PNP（或用無痕視窗），在 Claude Code 清除驗證後 Authenticate（Authorization Server 用 `https-pnp` 啟動） | 登入頁 → 輸入帳密 → 直接回到 bridge → 轉到 OAuth Server → Claude Code 登入完成，一次完成 |
| 4 | 直接開 `https://tp-caevm-vt01.corpnet.asus/PNP/` 正常登入 | 一般登入仍然導到首頁（回歸測試） |
| 5 | 未登入時開一個點圖或其他 PNP 內頁網址，登入後觀察 | 既有的 ReturnUrl 行為不變（和修改前一樣） |


請執行後確認
- [ ] #1：19 個測試全部通過
- [ ] #3：登入後不會停在首頁，Claude Code 的 /mcp 顯示 pnp-mcp 已連線，ping 顯示你的 PNP 帳號
- [ ] #4：一般登入後到首頁
- [ ] #5：和修改前的行為相同
- [ ] 如果 #3 還是停在首頁，請告訴我登入頁網址裡 ReturnUrl= 的值（遮掉 nonce）

**卡在登入畫面**
修改完程式，輸入帳號密碼後，確實不會導頁到PNP首頁了。但又出現了另外一個問題，變成一直卡在帳號密碼的輸入頁。
{% asset_image login_processing.jpg login_processing %}

下圖可以看到最後一個302轉址是執行到/connect/authorize
{% asset_image 302.jpg 302 %}

依照下面的302順序，可以知道<span style="color: red;">最後是轉回了claude code的虛擬伺服器</span>：
POST /PNP/Account/Login（登入成功）
  → 302 /PNP/sso/bridge?...          ← 這次新增的「直接回到 bridge」有作用
  → 302 localhost:7280/.../bridge-callback?bridgeCode=...
  → （Authorization Server 呼叫 PNP redeem）
  → 302 localhost:7280/connect/authorize?...&__nonce=... (<span style="color: red;">執行CompleteAuthorizationAsync</span>)
  → 302 localhost:5056/callback?code=...   ← Claude Code 收到 code，登入完成

**為什麼畫面停在登入頁**
最後一筆 302 應該是 Authorization Server 的 /connect/authorize，它的 Location 是：
http://localhost:5056/callback?code=...&state=...&iss=...
瀏覽器確實有依照這個 Location 送出請求（不然 Claude Code 不會拿到 code、也不會登入成功）。<span style="color:red;">但 Claude Code 的臨時伺服器收到 code 後的回應方式（或直接關閉連線），讓瀏覽器沒有顯示新的頁面，開發者工具裡也就只看到停在那筆 302。</span>

接下來就要解決這個問題。
#
#
#
---
## /sso/bridge 發出 code 後顯示「PNP Login Successful」提示頁

這一步在做什麼

把 SsoBridgeController 最後的 return Redirect(...) 改成回傳一個簡單的 HTML 頁面：顯示提示文字，並用 <meta http-equiv="refresh"> 在 1 秒後自動前往原本要轉址的網址。OAuth Server 不需要任何修改，因為瀏覽器還是會帶著同樣的 bridgeCode、nonce 前往 bridge-callback。

修改 PCBRepairNavi/Controllers/SsoBridgeController.cs

1. 檔案開頭加上：
``` csharp
using System.Text;
```

2. 把 Bridge 方法最後這段：
``` csharp
                string separator = return_url.Contains("?") ? "&" : "?";
                return Redirect(return_url + separator +
                                "bridgeCode=" + Uri.EscapeDataString(code) +
                                "&nonce=" + Uri.EscapeDataString(nonce));
```
改成：
``` csharp
                string separator = return_url.Contains("?") ? "&" : "?";
                string location = return_url + separator +
                                  "bridgeCode=" + Uri.EscapeDataString(code) +
                                  "&nonce=" + Uri.EscapeDataString(nonce);
                return ContinuePage(location);
```

3. 在 IsAllowedReturnUrl 方法之前，新增：
``` csharp
        /// <summary>
        /// 顯示「PNP 驗證成功」頁面，1 秒後自動前往 return_url。
        /// 以頁面取代 302：流程最後一站（MCP Client 的 localhost 回呼）通常不顯示內容，瀏覽器會保留最後顯示的頁面，
        /// 使用者因此看到這個提示，而不是停在 PNP 登入頁
        /// </summary>
        private ContentResult ContinuePage(string location)
        {
            // 屬性值必須編碼（& → &amp;，SECURITY.md §9.1）；location 由後端組成，return_url 已通過白名單
            string href = HttpUtility.HtmlAttributeEncode(location);
            string html =
                "<!DOCTYPE html><html><head><meta charset=\"utf-8\">" +
                "<meta http-equiv=\"refresh\" content=\"1;url=" + href + "\">" +
                "<title>PNP Login Successful</title></head>" +
                "<body style=\"font-family:sans-serif;text-align:center;margin-top:15%\">" +
                "<h2>PNP Login Successful</h2>" +
                "<p>PNP 驗證成功，正在返回授權流程。完成後可以關閉此分頁。</p>" +
                "<p><a href=\"" + href + "\">若沒有自動跳轉，請點此繼續</a></p>" +
                "</body></html>";
            return Content(html, "text/html", Encoding.UTF8);
        }
```

幾個重點說明
1. 為什麼用 `<meta http-equiv="refresh">`，而不用 JavaScript：PNP 的 CSP 是 script-src 'self'，頁面裡的行內 `<script>` 會被擋下（除非處理 nonce）。meta refresh 不受 script-src 限制，也不需要額外的 .js 檔。
2. HTML 屬性編碼：網址裡有 &，放進 href／content 時必須轉成 &amp;。SECURITY.md §9.1 就是這類「href 引號與 & 處理錯誤」被 AppScan 抓到的例子。HttpUtility.HtmlAttributeEncode 也會處理 "，防止網址跳出屬性。
3. 不是新的開放轉址：location 由後端組成，return_url 已經通過白名單的逐字比對，code、nonce 都經過 Uri.EscapeDataString。和原本的 302 相比，只是換成「顯示頁面後再前往」。
4. 快取設定沿用：Bridge 方法開頭已經設定 no-store，這個頁面（裡面含有 code）也不會被快取。
5. `<a>` 連結是備援：少數瀏覽器或企業設定會停用 meta refresh，使用者可以手動點擊繼續。
6. 多 1 秒：讓使用者看得到提示。如果覺得太慢，可以把 1;url= 改成 0;url=。這樣畫面最後還是會停在提示頁，只是跳轉前一閃而過。
7. OAuth Server、Claude Code 都不受影響：它們看到的請求和原本完全相同（GET bridge-callback?bridgeCode=...&nonce=...），只是由瀏覽器 1 秒後送出，而不是立即送出。bridgeCode 有 60 秒效期，1 秒不影響。
8. 和交接文件的規格差異：設計文件第 4.1 節寫的是「302 導回」，這裡改成「200 頁面 + 自動前往」，行為等價。之後更新文件時會一併註明。


測試步驟
用 tp-caevm-vt01 發行到 /PNP，Authorization Server 用 https-pnp 啟動。
| # | 操作 | 驗證什麼 |
|:---:|---|---|
| 1 | 瀏覽器已登入 PNP，在 Claude Code 清除驗證後 Authenticate | 顯示「PNP Login Successful」約 1 秒後繼續；Claude Code 登入成功；畫面最後停在提示頁 |
| 2 | 先登出 PNP，再做一次 #1 | 登入頁 → 提示頁 → Claude Code 登入成功；畫面停在提示頁，不再停在登入頁 |
| 3 | 測試 #1 的提示頁上按右鍵 →「檢視網頁原始碼」 | href 和 content 裡的 `&` 都是 `&amp;` |


請執行後確認
- [ ] #1、#2：Claude Code 登入成功，ping 顯示你的 PNP 帳號，瀏覽器最後顯示「PNP Login Successful」
- [ ] #3：原始碼裡的網址是 ...bridgeCode=...&amp;nonce=...
{% asset_image url_encoded.jpg url_encoded%}
- [ ] 一併回報前一步的回歸測試 #4（一般登入到首頁）和 #5（點圖網址的 ReturnUrl 行為不變）
#
#
#
---
## PostgreSQL 版 bridgeCode 存放實作

這一步在做什麼

新增 PostgresBridgeCodeStore，讓正式環境（多台主機）可以共用 bridgeCode，並用同一組 7 個契約測試，在你本機的 PostgreSQL 18 上驗證它和記憶體版行為完全一致。同時準備好建表腳本，之後交給 DBA。

我查了 PNP 現有的 PostgreSQL 存取方式：Repository/PGSQLDataContext.cs:11 有 public static string ConnStr（已解密的 PGSQLConnection），專案也已經有 Npgsql 4.1.14 和 Dapper 2.1.35，不需要新增套件。

1. 新增建表腳本 Database/PostgreSQL/001_create_sso_bridge_code.sql（repo 根目錄）
``` sql
-- SSO bridgeCode 儲存（PCBRepairNavi PostgresBridgeCodeStore）
-- OAuth repo docs/Handoff-ResourceServer.md 第8.5節
-- 時間欄位一律存 UTC（timestamp without time zone），由程式以 DateTimeKind.Utc 讀寫
-- 兌換時以 DELETE ... RETURNING 原子性地取出並刪除（單次使用）；未兌換的過期資料由 DeleteExpired 清除

CREATE TABLE IF NOT EXISTS sso_bridge_code (
    code_hash             char(64)      NOT NULL PRIMARY KEY,   -- SHA256(bridgeCode) 小寫16進位，不存 code 原文
    nonce                 varchar(256)  NOT NULL,
    expires_at_utc        timestamp     NOT NULL,                -- 發出後 60 秒
    user_name             varchar(128)  NOT NULL,
    site_code             varchar(64)   NOT NULL,
    token_id              integer       NOT NULL,
    ticket_expiration_utc timestamp     NOT NULL,
    created_at_utc        timestamp     NOT NULL DEFAULT (now() AT TIME ZONE 'utc')
);

CREATE INDEX IF NOT EXISTS ix_sso_bridge_code_expires_at ON sso_bridge_code (expires_at_utc);
```

2. 本機建立測試資料庫並執行腳本

用 DBeaver 或 psql 連到本機 PostgreSQL（localhost:5432），另外建一個資料庫，不要放在 Authorization Server 的 OAuth 資料庫裡：
``` sql
CREATE DATABASE pnp_test;
```
切換到 pnp_test，執行第 1 步的腳本。

3. 新增 PCBRepairNavi/Services/Implements/PostgresBridgeCodeStore.cs
``` csharp
using Dapper;
using Npgsql;
using PCBRepairNavi.Models.Sso;
using System;

namespace PCBRepairNavi.Services.Sso
{
    /// <summary>
    /// PostgreSQL 實作（正式環境，多台主機共用）。資料表見 Database/PostgreSQL/001_create_sso_bridge_code.sql。
    /// 時間以 UTC 存放於 timestamp（不含時區）欄位，讀出時標記為 DateTimeKind.Utc
    /// </summary>
    public class PostgresBridgeCodeStore : IBridgeCodeStore
    {
        private readonly string _connectionString;

        public PostgresBridgeCodeStore(string connectionString)
        {
            if (string.IsNullOrEmpty(connectionString))
            {
                throw new ArgumentException("PostgreSQL connection string is required.", nameof(connectionString));
            }
            _connectionString = connectionString;
        }

        public bool Create(BridgeCodeEntry entry)
        {
            if (entry == null || string.IsNullOrEmpty(entry.CodeHash))
            {
                return false;
            }

            // ON CONFLICT DO NOTHING：同一個 code_hash 已存在時不覆蓋，影響筆數為 0 → 回傳 false
            const string sql = @"
INSERT INTO sso_bridge_code (code_hash, nonce, expires_at_utc, user_name, site_code, token_id, ticket_expiration_utc)
VALUES (@CodeHash, @Nonce, @ExpiresAtUtc, @UserName, @SiteCode, @TokenId, @TicketExpirationUtc)
ON CONFLICT (code_hash) DO NOTHING";

            using (var cn = new NpgsqlConnection(_connectionString))
            {
                return cn.Execute(sql, entry) == 1;
            }
        }

        public BridgeCodeEntry TryRedeem(string codeHash, DateTime nowUtc)
        {
            if (string.IsNullOrEmpty(codeHash))
            {
                return null;
            }

            // 單一條 SQL 原子性地「取出並刪除」：同一個 code 並行兌換時，只有一個請求能拿到資料列。
            // 不在 WHERE 判斷過期：過期的 code 也一併刪除（作廢），與記憶體實作及 MockPnp 行為一致
            const string sql = @"
DELETE FROM sso_bridge_code
WHERE code_hash = @CodeHash
RETURNING code_hash AS CodeHash, nonce AS Nonce, expires_at_utc AS ExpiresAtUtc,
          user_name AS UserName, site_code AS SiteCode, token_id AS TokenId,
          ticket_expiration_utc AS TicketExpirationUtc";

            BridgeCodeEntry entry;
            using (var cn = new NpgsqlConnection(_connectionString))
            {
                entry = cn.QuerySingleOrDefault<BridgeCodeEntry>(sql, new { CodeHash = codeHash });
            }

            if (entry == null)
            {
                return null;
            }

            entry.ExpiresAtUtc = DateTime.SpecifyKind(entry.ExpiresAtUtc, DateTimeKind.Utc);
            entry.TicketExpirationUtc = DateTime.SpecifyKind(entry.TicketExpirationUtc, DateTimeKind.Utc);

            return entry.ExpiresAtUtc > nowUtc ? entry : null;
        }

        public int DeleteExpired(DateTime nowUtc)
        {
            const string sql = "DELETE FROM sso_bridge_code WHERE expires_at_utc <= @NowUtc";
            using (var cn = new NpgsqlConnection(_connectionString))
            {
                return cn.Execute(sql, new { NowUtc = nowUtc });
            }
        }
    }
}
```
namespace 和你的 InMemoryBridgeCodeStore 一致（PCBRepairNavi.Services.Sso），檔案也放在同一個資料夾。

4. 修改 PCBRepairNavi/App_Start/UnityConfig.cs
把之前加的這段：
``` csharp
            if (string.Equals(bridgeCodeStoreProvider, "InMemory", System.StringComparison.OrdinalIgnoreCase))
            {
                container.RegisterType<IBridgeCodeStore, InMemoryBridgeCodeStore>(new ContainerControlledLifetimeManager());
            }
```
改成：
``` csharp
            if (string.Equals(bridgeCodeStoreProvider, "InMemory", System.StringComparison.OrdinalIgnoreCase))
            {
                container.RegisterType<IBridgeCodeStore, InMemoryBridgeCodeStore>(new ContainerControlledLifetimeManager());
            }
            else if (string.Equals(bridgeCodeStoreProvider, "PostgreSql", System.StringComparison.OrdinalIgnoreCase))
            {
                // 使用既有的 PGSQLConnection（PGSQLDataContext 已解密）；資料表須先由 DBA 建立，不存在時 SSO 端點回 503
                container.RegisterInstance<IBridgeCodeStore>(new PostgresBridgeCodeStore(Repository.PGSQLDataContext.ConnStr));
            }
```

5. 新增 PCBRepairNavi.Tests/PostgresBridgeCodeStoreTests.cs
``` csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;
using PCBRepairNavi.Services;
using PCBRepairNavi.Services.Sso;
using System;

namespace PCBRepairNavi.Tests
{
    /// <summary>
    /// 以 PostgreSQL 實作執行同一組契約測試（正式環境使用）。
    /// 需要本機 PostgreSQL 已建立 sso_bridge_code 資料表（Database/PostgreSQL/001_create_sso_bridge_code.sql），
    /// 並以環境變數 PNP_TEST_PG_CONNECTION 提供連線字串；未設定時標記為 Inconclusive（不算失敗），
    /// 讓沒有本機 PostgreSQL 的環境也能執行其他測試
    /// </summary>
    [TestClass]
    public class PostgresBridgeCodeStoreTests : BridgeCodeStoreContractTests
    {
        protected override IBridgeCodeStore CreateStore()
        {
            string connectionString = Environment.GetEnvironmentVariable("PNP_TEST_PG_CONNECTION");
            if (string.IsNullOrEmpty(connectionString))
            {
                Assert.Inconclusive("未設定環境變數 PNP_TEST_PG_CONNECTION，略過 PostgreSQL 契約測試。");
            }

            var store = new PostgresBridgeCodeStore(connectionString);
            // 每個測試前清空資料表，避免前一次測試留下的資料影響結果（測試專用資料庫）
            store.DeleteExpired(new DateTime(9999, 1, 1, 0, 0, 0, DateTimeKind.Utc));
            return store;
        }
    }
}
```

6. 設定測試用的連線字串並執行
連線字串放在使用者層級的環境變數，不寫進任何檔案。設定後要重新啟動 Visual Studio，測試總管才讀得到：
``` bash
[Environment]::SetEnvironmentVariable('PNP_TEST_PG_CONNECTION', 'Host=localhost;Port=5432;Database=pnp_test;Username=<帳號>;Password=<密碼>', 'User')
```

幾個重點說明
1. 用 DELETE ... RETURNING，而不是交接文件提案的 UPDATE ... SET used = true：效果相同，都是「單一條 SQL 取出並作廢」，PostgreSQL 會鎖住那一列，並行的請求中只有一個能拿到。用 DELETE 的好處是：
   - 和記憶體版的 TryRemove 行為一模一樣（取出即消失）
   - 不需要 used 欄位，已兌換的資料不會留在表裡
   - DeleteExpired 只需要清除「沒人兌換、自然過期」的資料
2. 過期判斷放在 C#，不放在 WHERE：交接文件的提案是 WHERE ... AND expires_at_utc > @now，但這樣過期的 code 不會被作廢，而契約測試 TryRedeem_Expired_ReturnsNullAndConsumes 要求「過期那次也要作廢」。所以先無條件取出並刪除，再在 C# 判斷是否過期。
3. ON CONFLICT DO NOTHING：重複的 code_hash 不會覆蓋原本的資料，對應契約測試 Create_DuplicateHash_ReturnsFalse。如果沒有主鍵或寫成「先刪後插」，這個測試就會抓到。
4. 時間用 timestamp（不含時區）存 UTC：Npgsql 4.x 處理 timestamptz 時，會把讀出的值轉成伺服器的本地時間，很容易出錯。存成不含時區的 timestamp、約定一律是 UTC，讀出時用 SpecifyKind 標記為 UTC，最單純。
5. Dapper 欄位對應：資料表用 snake_case，RETURNING ... AS CodeHash 這樣用別名對應到 C# 屬性。不要修改 Dapper 的全域設定（MatchNamesWithUnderscores），因為 PNP 其他地方也在用 Dapper。
6. 連線字串沿用 PGSQLDataContext.ConnStr：PNP 既有的 PostgreSQL 連線，已經處理好 AES 解密。不用另外設定，也不用在新的地方寫死解密金鑰。
7. 資料表不存在時：Web.config 的預設值是 PostgreSql，所以從這一步起，除了測試機以外的環境都會用 PostgreSQL 實作。在 DBA 建表之前，SSO 端點會因為 SQL 錯誤回 503（SsoBridgeController、InternalSsoApiController 都有 try/catch），PNP 其他功能完全不受影響。
8. 測試前清空資料表：DeleteExpired(9999 年) 會刪除所有資料，讓每個測試都從空表開始。所以 pnp_test 只能當測試專用，不要指到有真實資料的資料庫。
9. 沒設定環境變數時是 Inconclusive，不是失敗：其他人的電腦、或之後的建置機沒有 PostgreSQL，也能正常跑其他測試。

測試步驟

| # | 操作 | 驗證什麼 |
|:---:|---|---|
| 1 | 建置，在測試總管執行 PostgresBridgeCodeStoreTests | PostgreSQL 實作通過同一組 7 個契約測試，特別是並行兌換只有 1 個成功 |
| 2 | 執行全部測試 | PCBRepairNavi.Tests 共 26 個（記憶體 7、PostgreSQL 7、HMAC 6、BridgeCodeHelper 2、SsoBridgeRedirectHelper 4），全部通過 |
| 3 | 刻意改壞：把 TryRedeem 的 `DELETE FROM sso_bridge_code` 改成 `SELECT code_hash AS CodeHash, ... FROM sso_bridge_code`（只讀不刪，並把 RETURNING 那幾行移到 SELECT 後面），重跑後再改回 | PostgreSQL 版本的契約測試也能抓到「單次使用被破壞」 |
| 4 | 發行到測試機 /PNP，用 Claude Code 跑一次登入 | 測試機仍然用記憶體版（transform 設定 InMemory），這次的修改沒有影響 |
第 3 步如果覺得改 SQL 太麻煩，可以跳過，記憶體版本已經證明這組測試能抓到這類錯誤。

請執行後確認
- [ ] #1：PostgresBridgeCodeStoreTests 7 個通過（不是 Inconclusive；如果是 Inconclusive，代表 VS 沒讀到環境變數，請重新啟動 VS）
- [ ] #2：26 個全部通過
- [ ] #3（如果有做）：TryRedeem_SecondTime_ReturnsNull、TryRedeem_Expired_ReturnsNullAndConsumes、TryRedeem_Concurrent_OnlyOneSucceeds 失敗；改回後通過
- [ ] #4：測試機的登入流程正常
- [ ] 如果出現 FileNotFoundException 或組件版本相關的錯誤（測試專案載入 Npgsql 的相依套件時可能發生），請貼上錯誤訊息
- [ ] 回報時，請不要貼出 PostgreSQL 的密碼
#
#
#
---
## bridgeCode 定期清除（比照 OAuth 的 PendingAuthorizeRequestCleanupService）
這一步在做什麼

網站啟動時，開一個 IIS 認得的背景工作：啟動時先清一次，之後每小時清一次過期的 bridgeCode。和 OAuth 專案的 PendingAuthorizeRequestCleanupService 是同一個模式，換成 .NET Framework 的 API。記憶體版、PostgreSQL 版都適用。

1. 新增 PCBRepairNavi/Services/Implements/UnavailableBridgeCodeStore.cs和 InMemoryBridgeCodeStore、PostgresBridgeCodeStore 放在同一個資料夾，namespace 也相同。
``` csharp
using PCBRepairNavi.Models.Sso;
using System;

namespace PCBRepairNavi.Services.Sso
{
    /// <summary>
    /// BridgeCodeStore.Provider 不是支援的值時使用的存放元件：每個方法都拋出例外。
    /// 讓 IBridgeCodeStore 一定有註冊，Controller 可以用建構子注入；
    /// 呼叫時的例外由 Controller 既有的 try/catch 轉成 503，只讓 SSO 失敗，不影響網站其他功能
    /// </summary>
    public class UnavailableBridgeCodeStore : IBridgeCodeStore
    {
        private const string Message = "BridgeCodeStore is not configured. Check Web.config appSettings 'BridgeCodeStore.Provider' (InMemory or PostgreSql).";

        public bool Create(BridgeCodeEntry entry)
        {
            throw new InvalidOperationException(Message);
        }

        public BridgeCodeEntry TryRedeem(string codeHash, DateTime nowUtc)
        {
            throw new InvalidOperationException(Message);
        public BridgeCodeEntry TryRedeem(string codeHash, DateTime nowUtc)
        {
            throw new InvalidOperationException(Message);
        }

        public int DeleteExpired(DateTime nowUtc)
        {
            throw new InvalidOperationException(Message);
        }
    }
}
```

2. 新增 PCBRepairNavi/App_Start/BridgeCodeCleanupService.cs
用 VS 的「加入 → 新增項目」建立，舊式 csproj 才會加上 <Compile Include>。
``` csharp
using PCBRepairNavi.Helpers;
using PCBRepairNavi.Services;
using PCBRepairNavi.Services.Interfaces;
using System;
using System.Threading;
using System.Threading.Tasks;
using System.Web.Hosting;

namespace PCBRepairNavi
{
    /// <summary>
    /// 定期清除過期的 bridgeCode：啟動時先清一次，之後每隔 Interval 清一次。
    /// 比照 OAuth.AuthorizationServer 的 PendingAuthorizeRequestCleanupService（BackgroundService + PeriodicTimer）；
    /// .NET Framework 沒有 BackgroundService，改用 IIS 認得的 HostingEnvironment.QueueBackgroundWorkItem。
    /// 由 UnityConfig 在建立存放元件時呼叫 Start，直接交付同一個物件，背景執行緒不向容器取得服務。
    /// IIS 閒置關閉或回收時迴圈會停止，下次網站啟動時重新開始（閒置時不會產生新的 bridgeCode，不需要清除）。
    /// 多台主機時每台各自清除，DeleteExpired 為冪等操作
    /// </summary>
    public static class BridgeCodeCleanupService
    {
        private static readonly TimeSpan Interval = TimeSpan.FromHours(1);
        private static int _started;

        /// <summary>啟動背景清除；重複呼叫只會啟動一次</summary>
        /// <param name="store">與 Unity 註冊的同一個存放元件物件</param>
        /// <param name="logService">寫入清除結果；背景執行緒沒有 HttpContext，Elmah 無法記錄</param>
        public static void Start(IBridgeCodeStore store, ILogService logService)
        {
            if (store == null || Interlocked.Exchange(ref _started, 1) == 1)
            {
                return;
            }
            HostingEnvironment.QueueBackgroundWorkItem(cancellationToken => RunAsync(store, logService, cancellationToken));
        }

        /// <summary>清除一次。store 為 null 時略過，回傳 0。獨立成方法以便單元測試</summary>
        public static int RunOnce(IBridgeCodeStore store, DateTime nowUtc)
        {
            return store == null ? 0 : store.DeleteExpired(nowUtc);
        }

        private static async Task RunAsync(IBridgeCodeStore store, ILogService logService, CancellationToken cancellationToken)
        {
            while (!cancellationToken.IsCancellationRequested)
            {
                try
                {
                    int deleted = RunOnce(store, DateTime.UtcNow);
                    logService.TryLog($"[SSO][bridge-cleanup] Cleanup completed. Deleted={deleted}");
                }
                catch (Exception ex)
                {
                    // 清除失敗不影響主要功能，記 log 後等下一輪再試
                    logService.TryLog($"[SSO][bridge-cleanup] Cleanup failed. {ex.GetType().Name}: {OneLine(ex.Message)}");
                }

                try
                {
                    await Task.Delay(Interval, cancellationToken).ConfigureAwait(false);
                }
                catch (OperationCanceledException)
                {
                    return;   // IIS 關閉或回收：結束迴圈
                }
            }
        }

        private static string OneLine(string value)
        {
            if (string.IsNullOrEmpty(value)) return "-";
            string s = value.Replace("\r", " ").Replace("\n", " ");
            return s.Length > 200 ? s.Substring(0, 200) : s;
        }
    }
}
```

3. 新增 PCBRepairNavi.Tests/BridgeCodeCleanupServiceTests.cs
``` csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;
using PCBRepairNavi;
using PCBRepairNavi.Models.Sso;
using PCBRepairNavi.Services.Sso;
using System;

namespace PCBRepairNavi.Tests
{
    /// <summary>
    /// 定期清除的單次邏輯（RunOnce）。背景迴圈本身依賴 IIS（HostingEnvironment），需於部署後確認 log
    /// </summary>
    [TestClass]
    public class BridgeCodeCleanupServiceTests
    {
        private static readonly DateTime Now = new DateTime(2026, 12, 10, 8, 0, 0, DateTimeKind.Utc);

        /// <summary>只刪除過期的資料，並回傳刪除筆數；未過期的仍可兌換</summary>
        [TestMethod]
        public void RunOnce_DeletesOnlyExpired()
        {
            var store = new InMemoryBridgeCodeStore();
            store.Create(new BridgeCodeEntry { CodeHash = "expired", Nonce = "n", ExpiresAtUtc = Now.AddSeconds(-1) });
            store.Create(new BridgeCodeEntry { CodeHash = "valid", Nonce = "n", ExpiresAtUtc = Now.AddSeconds(60) });

            Assert.AreEqual(1, BridgeCodeCleanupService.RunOnce(store, Now));
            Assert.IsNotNull(store.TryRedeem("valid", Now));
        }

        /// <summary>存放元件未設定（Resolve 回傳 null）時略過，不可拋出例外讓背景迴圈中斷</summary>
        [TestMethod]
        public void RunOnce_NullStore_ReturnsZero()
        {
            Assert.AreEqual(0, BridgeCodeCleanupService.RunOnce(null, Now));
        }
    }
}
```

4. 修改 PCBRepairNavi/App_Start/UnityConfig.cs
把目前的存放元件註冊區塊，整段換成：
``` csharp
            // SSO bridgeCode 儲存（Handoff-ResourceServer.md 第8.5節）：依 Web.config 切換實作。
            // 自己建立一個物件，註冊給 Unity（RegisterInstance = Singleton，bridge、redeem 以建構子注入取得的就是它），
            // 並交給定期清除服務，背景清除直接使用這個物件，不需要向容器取得服務。
            // 設定值不支援時註冊 UnavailableBridgeCodeStore（呼叫即拋例外 → SSO 端點回 503），不啟動清除，不影響 PNP 其他功能
            IBridgeCodeStore bridgeCodeStore;
            string bridgeCodeStoreProvider = WebConfigurationManager.AppSettings["BridgeCodeStore.Provider"];
            if (string.Equals(bridgeCodeStoreProvider, "InMemory", System.StringComparison.OrdinalIgnoreCase))
            {
                bridgeCodeStore = new InMemoryBridgeCodeStore();
            }
            else if (string.Equals(bridgeCodeStoreProvider, "PostgreSql", System.StringComparison.OrdinalIgnoreCase))
            {
                // 使用既有的 PGSQLConnection（PGSQLDataContext 已解密）；資料表須先由 DBA 建立，不存在時 SSO 端點回 503
                bridgeCodeStore = new PostgresBridgeCodeStore(Repository.PGSQLDataContext.ConnStr);
            }
            else
            {
                bridgeCodeStore = new UnavailableBridgeCodeStore();
            }

            container.RegisterInstance<IBridgeCodeStore>(bridgeCodeStore);

            if (!(bridgeCodeStore is UnavailableBridgeCodeStore))
            {
                BridgeCodeCleanupService.Start(bridgeCodeStore, new TxtLogService(txtFilePath));
            }
```

5. 修改 PCBRepairNavi/Controllers/SsoBridgeController.cs
(a) 欄位和建構子：
``` csharp
        private readonly ILogService _logService;
        private readonly IBridgeCodeStore _bridgeCodeStore;

        public SsoBridgeController(ILogService logService, IBridgeCodeStore bridgeCodeStore)
        {
            _logService = logService;
            _bridgeCodeStore = bridgeCodeStore;
        }
```
(b) 第 80～85 行，刪除這段：
``` csharp
                IBridgeCodeStore store = BridgeCodeStoreResolver.Resolve();
                if (store == null)
                {
                    Log("Rejected. Reason=StoreNotConfigured (check BridgeCodeStore.Provider)");
                    return PlainStatus(503, "Service Unavailable");
                }
```
(c) 後面的 if (!store.Create(entry)) 改成：
``` csharp
if (!_bridgeCodeStore.Create(entry))
```

6. 修改 PCBRepairNavi/Controllers/InternalSsoApiController.cs
(a) 建構子：
``` csharp
        private readonly IBridgeCodeStore _bridgeCodeStore;

        public InternalSsoApiController(ILogService logService, IBridgeCodeStore bridgeCodeStore)
            : base(logService)
        {
            _bridgeCodeStore = bridgeCodeStore;
        }
```
(b) Redeem 裡，刪除這段：
``` csharp
            IBridgeCodeStore store = BridgeCodeStoreResolver.Resolve();
            if (store == null)
            {
                Log("redeem", "Rejected. Reason=StoreNotConfigured (check BridgeCodeStore.Provider)");
                return JsonStatus(503, new { message = "Service Unavailable" });
            }
```
(c) entry = store.TryRedeem(...) 改成：
``` csharp
    entry = _bridgeCodeStore.TryRedeem(BridgeCodeHelper.Hash(req.Code), DateTime.UtcNow);
```

7. 新增 PCBRepairNavi.Tests/UnavailableBridgeCodeStoreTests.cs
``` csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;
using PCBRepairNavi.Services.Sso;
using System;

namespace PCBRepairNavi.Tests
{
    /// <summary>
    /// 設定值不支援時的存放元件：每個方法都必須拋出例外（由 Controller 的 try/catch 轉成 503），
    /// 不可默默成功（否則 bridge 會發出存不進去的 code，使用者登入到一半才失敗）
    /// </summary>
    [TestClass]
    public class UnavailableBridgeCodeStoreTests
    {
        [TestMethod]
        public void AllMethods_ThrowInvalidOperationException()
        {
            var store = new UnavailableBridgeCodeStore();

            Assert.ThrowsException<InvalidOperationException>(() => store.Create(new PCBRepairNavi.Models.Sso.BridgeCodeEntry { CodeHash = "h" }));
            Assert.ThrowsException<InvalidOperationException>(() => store.TryRedeem("h", DateTime.UtcNow));
            Assert.ThrowsException<InvalidOperationException>(() => store.DeleteExpired(DateTime.UtcNow));
        }
    }
}
```

幾個重點說明
1. 「同一個物件」一目了然：UnityConfig 裡的 bridgeCodeStore 變數，同時交給 RegisterInstance（bridge、redeem 經由建構子注入取得）和 BridgeCodeCleanupService.Start（背景清除）。


測試步驟
| 操作 | 驗證什麼 |
|---|---|
| 建置 | 沒有錯誤；確認專案裡已經沒有 `BridgeCodeStoreResolver`、Global.asax.cs 沒有呼叫 `Start()` |
| 執行全部測試 | 29 個通過（新增 `UnavailableBridgeCodeStoreTests` 1 個） |
| 發行到測試機 /PNP，開啟 PNP 首頁 | 網站正常啟動 |
| 開 `test_log.txt`，按 Ctrl + F5 | 出現 `[SSO][bridge-cleanup] Cleanup completed. Deleted=0`：背景清除第一次真正執行 |
| Claude Code（Authorization Server 用 `https-pnp`）清除驗證後重新登入，呼叫 ping 和 ECN/RCN | bridge、redeem 的建構子注入正常，流程不變 |
| （選做）從 bridge 取一個 code 不兌換，1 小時後看 log | `Deleted=1`：背景清的是 bridge 用的同一個物件 |

**#6的測試流程：**
1. 用已經登入測試機 PNP 的瀏覽器，開啟：
https://tp-caevm-vt01.corpnet.asus/PNP/sso/bridge?return_url=https%3A%2F%2Flocalhost%3A7280%2Fconnect%2Fauthorize%2Fbridge-callback&nonce=cleanup001
2. 看到「PNP Login Successful」，接著轉到 localhost:7280 並顯示錯誤，這是正常的。網址列出現 bridgeCode= 就代表 code 已經發出並存進去了。
3. 測試時，把BridgeCodeCleanupService.cs過期時間改為2分鐘
``` csharp
private static readonly TimeSpan Interval = TimeSpan.FromMinutes(2);
```
4. 查看log.
{% asset_image expire_test.jpg expire_test %}


請執行後確認
- [ ] #1：建置成功
- [ ] #2：29 個測試通過
- [ ] #3：PNP 首頁正常
- [ ] #4：有 Cleanup completed. Deleted=0
- [ ] #5：登入流程正常，ping 顯示你的 PNP 帳號
#
#
#
---
## 驗證「PNP 登出後，refresh_token 換新被拒」

這一步在做什麼
確認整條撤銷連動是通的：

使用者在 PNP 登出（UserToken.LogoutTime 被寫入）
→ access_token 過期，Claude Code 拿 refresh_token 去換新的
→ Authorization Server 呼叫 PNP 的 token-status（密鑰 B）
→ PNP 回 {"active":false}
→ Authorization Server 拒絕換新 → Claude Code 要求重新登入

token-status 本身之前已經用腳本測過（active: true／false 都驗證過），但「Authorization Server 在 refresh 時真的有呼叫它，而且會依結果拒絕」還沒有在真正的 PNP 上驗證過。
access_token 的效期是 30 分鐘，為了不用每次等 30 分鐘，暫時把效期改成 2 分鐘，驗證完再改回來（和上次 Interval 的做法相同）。


1. 暫時修改 OAuth repo 的 OAuth.AuthorizationServer/Program.cs
找到：
``` csharp
        options.SetAccessTokenLifetime(TimeSpan.FromMinutes(30));
```
改成：
``` csharp
        // TODO：測試「PNP 登出後 refresh 被拒」用 2 分鐘，驗證完成後改回 TimeSpan.FromMinutes(30)
        options.SetAccessTokenLifetime(TimeSpan.FromMinutes(2));
```

2. 啟動服務
- Authorization Server：dotnet run --launch-profile https-pnp（身分來源是測試機 PNP）
- MCP Server：dotnet run --launch-profile https
- 確認預設瀏覽器已經登入測試機的 PNP


幾個重點說明
1. 為什麼要先等 access_token 過期：Claude Code 只有在 access_token 過期（或被 MCP Server 拒絕）時，才會拿 refresh_token 去換新的。Authorization Server 也只有在換新的時候，才會向 PNP 確認登入狀態。
2. 過期要多等一點時間：MCP Server 驗證 token 時容許 30 秒的時鐘差（ClockSkew），所以實際上大約 2 分 30 秒後，token 才會被拒絕。保險起見，等 3 分鐘以上。
3. 先做「沒登出」的對照組：先確認「沒登出時 refresh 會成功」，才能證明之後的失敗是因為登出，而不是 refresh 本身就壞了。
4. PNP 的登出會寫入 UserToken.LogoutTime：這正是 IsTokenActive 判斷的依據（LogoutTime IS NULL）。所以一定要用 PNP 網頁上的登出功能，不能只是關掉瀏覽器或清除 cookie，否則 UserToken 不會被標記為登出。
5. 這一步只改 Authorization Server 的設定：PNP、MCP Server 都不用改，也不用重新發行。


測試步驟
| 操作 | 驗證什麼 |
|---|---|
| Claude Code（`D:\Homer\Test\mcp`，記得設定 `NODE_EXTRA_CA_CERTS`）：`/mcp` → `pnp-mcp` → 清除驗證 → Authenticate；然後呼叫 ping | 登入成功，ping 顯示你的 PNP 帳號 |
| 等 3 分鐘以上，再呼叫一次 ping | 對照組：access_token 已過期，Claude Code 自動 refresh，PNP 回 `active:true`，refresh 成功，ping 正常回應，不需要重新登入 |
| 在瀏覽器的 PNP 網頁按「登出」 | — |
| 再等 3 分鐘以上，呼叫 ping | refresh 時 PNP 回 `active:false`，Authorization Server 拒絕，Claude Code 要求重新驗證（或回報驗證失敗） |
| 查看 PNP 的 `test_log.txt`（Ctrl + F5） | 第 2 步之後有一筆 `[InternalApi][sso.token-status] TokenId=... Active=True`；第 4 步之後有一筆 `Active=False`，而且兩筆的 TokenId 相同 |
| 查看 Authorization Server 主控台 | 第 4 步時有 refresh 被拒的 log |


請執行後確認
- [ ] #1：登入成功
- [ ] #2：不需要重新登入，ping 正常
- [ ] #4：Claude Code 要求重新驗證，或顯示驗證失敗
{% asset_image call_mcp_fail.jpg call_mcp_fail%}
- [ ] #5：test_log.txt 有 Active=True 和 Active=False 兩筆，TokenId 相同
{% asset_image log_tokenid.jpg log_tokenid %}
- [ ] #6：Authorization Server 主控台有 refresh 被拒的訊息（請貼給我，遮掉 token）
{% asset_image refresh_fail.jpg refresh_fail %}
- [ ] 測完後，把 Program.cs 改回 30 分鐘，並用 git status 確認 OAuth repo 沒有殘留這個修改


**補充：為什麼登出pnp後，refresh token就會失敗**

因為 refresh_token 裡記著這次 PNP 登入的 tokenId。Authorization Server 每次換新 token 時，都會拿這個 tokenId 回去問 PNP「這次登入還有效嗎」，而 PNP 的登出正好會把這個 tokenId 標記為已登出。

整條鏈：從 PNP 登入到 refresh 被拒

1. PNP 登入時，產生一個 tokenId
AccountController.Login 登入成功時，會在 SQL Server 的 UserToken 表新增一筆紀錄，這筆的 ID 就是 tokenId。這個 tokenId 會寫進 .ASPXAUTH 的 UserData：siteCode=...;tokenId=12345;

2. bridge／redeem 把 tokenId 交給 Authorization Server
- /sso/bridge 從 .ASPXAUTH 解出 tokenId，存進 bridgeCode。
- redeem 時回傳 { "userName", "siteCode", "tokenId": 12345, "ticketExpiration" }。

3. Authorization Server 把 tokenId 存進 token
AuthorizationController.cs:299：
identity.SetClaim("token_id", pending.TokenId?.ToString());
這個 claim 會同時存在 access_token 和 refresh_token 裡。refresh_token 是加密的，只有 Authorization Server 解得開。

4. PNP 登出時，標記這個 tokenId
在 PNP 網頁按「登出」，PNP 會把 UserToken 裡 ID = 12345 那一筆的 LogoutTime 寫上登出時間。

5. refresh 時，Authorization Server 回去問 PNP
AuthorizationController.cs:211-253，換新 token 的流程：
``` csharp
else if (request.IsRefreshTokenGrantType())
{
    // 從 refresh_token 解出建立時的身分資料
    var tokenIdClaim = result.Principal.GetClaim("token_id");             // ← 12345
    ...
    // 第1層：向身分來源查詢 tokenId 是否已被登出/被踢（查詢失敗也視為未通過）
    var isActive = await _identityProviderClient.IsTokenActiveAsync(provider, int.Parse(tokenIdClaim));
    if (!isActive)
    {
        await RevokeTokenChainAsync(result.Principal);                    // ← 撤銷整條 token 鏈
        return RejectRefreshToken("PNP tokenId 已被登出/被踢。", userName);
    }

    // 第2層：ticketExpiration 絕對上限（PNP 登入的 12 小時效期）
    ...
}
```
IsTokenActiveAsync 就是用 HMAC 密鑰 B 呼叫 PNP 的 POST /api/internal/sso/token-status，送出 {"tokenId":12345}。

6. PNP 回答「已登出」
InternalSsoApiController.TokenStatus 呼叫：
``` sql
SELECT COUNT(*) FROM "UserToken" WHERE "ID" = 12345 AND "LogoutTime" IS NULL
```
第 4 步已經寫入 LogoutTime，查詢結果是 0 → 回傳 {"active": false}。

7. Authorization Server 拒絕，並撤銷整條鏈
isActive 是 false，所以：
- RevokeTokenChainAsync：撤銷這次授權底下所有的 access_token 和 refresh_token
- 回傳錯誤給 Claude Code，Claude Code 只能要求使用者重新登入

比喻
tokenId 像是 PNP 發給這次登入的場次編號。Authorization Server 每次幫你換新的通行證之前，都會打電話給 PNP 確認：「12345 號場次還在嗎？」你在 PNP 按登出，就等於把 12345 號場次結束了，下次確認時 PNP 就回答「已結束」，Authorization Server 就不再發通行證，連你手上還沒用完的備用通行證也一起作廢。

兩個補充
{% asset_image table.jpg table %}
這也說明了上一則提到的延遲：這個檢查只在 refresh 時才做。手上的 access_token 還沒過期前，MCP Server 不會去問 PNP，所以登出後最多還能用 30 分鐘。