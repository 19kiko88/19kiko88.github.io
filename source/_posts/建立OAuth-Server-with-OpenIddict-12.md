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
{% asset_image url_encoded.jpg url_encoded%}


請執行後確認
- [ ] #1、#2：Claude Code 登入成功，ping 顯示你的 PNP 帳號，瀏覽器最後顯示「PNP Login Successful」
- [ ] #3：原始碼裡的網址是 ...bridgeCode=...&amp;nonce=...
- [ ] 一併回報前一步的回歸測試 #4（一般登入到首頁）和 #5（點圖網址的 ReturnUrl 行為不變）