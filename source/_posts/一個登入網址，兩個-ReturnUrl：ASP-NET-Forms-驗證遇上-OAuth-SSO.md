---
title: 一個登入網址，兩個 ReturnUrl：ASP.NET Forms 驗證遇上 OAuth SSO
date: 2026-12-07 15:32:18
p@ssword: 7533967
categories:
  - 後端開發
tags:
  - OAuth
  - OpenIddict
---
最近在一個既有的 ASP.NET MVC 5（.NET Framework 4.7.2、Forms 驗證）網站上，實作 OAuth 授權流程需要的 SSO bridge 端點。
測試「使用者尚未登入」的情境時，看到瀏覽器停在這樣的登入頁網址：
<!-- more -->
#
#
#
---
最近在一個既有的 ASP.NET MVC 5（.NET Framework 4.7.2、Forms 驗證）網站上，實作 OAuth 授權流程需要的 SSO bridge 端點。
測試「使用者尚未登入」的情境時，看到瀏覽器停在這樣的登入頁網址：

    https://pnp.example/Pnp/Account/Login
      ?ReturnUrl=%2fPNP%2fsso%2fbridge%3freturn_url%3dhttps%253A%252F%252Flocalhost%253A7280%252Fconnect%252Fauthorize%252Fbridge-callback%26nonce%3d<nonce>
      &return_url=https%3A%2F%2Flocalhost%3A7280%2Fconnect%2Fauthorize%2Fbridge-callback
      &nonce=<nonce>

同時有 `ReturnUrl` 和 `return_url`，還各出現兩次，一開始完全分不清楚。以下是整理後的理解。

---

## 背景：SSO bridge 在做什麼

OAuth 的 Authorization Server 本身沒有帳號資料，要靠既有網站確認「這個人是誰」：

1. Authorization Server 把瀏覽器導到網站的 `/sso/bridge?return_url=<Authorization Server 的回呼網址>&nonce=...`
2. 網站讀取使用者的登入 cookie（`.ASPXAUTH`），確認已登入後，產生一次性的 bridgeCode
3. 網站把瀏覽器送回 `return_url?bridgeCode=...&nonce=...`

如果使用者**還沒登入網站**，事情就多了一層。

---

## Q1：為什麼網址裡同時有 `ReturnUrl` 和 `return_url`？

它們是**兩個不同系統各自定義的參數**，只是名字很像：

| | `ReturnUrl`（大寫） | `return_url`（小寫、底線） |
|---|---|---|
| 誰定義的 | ASP.NET Forms 驗證（框架內建） | 自己的 SSO 設計，由 Authorization Server 送出 |
| 誰讀它 | 網站的登入 Action（`AccountController.Login`） | SSO bridge（`SsoBridgeController`） |
| 意思 | 「**登入網站後**，回到哪個**網站內的頁面**」 | 「**bridge 發完 code 後**，把瀏覽器送到哪個 **Authorization Server 網址**」 |
| 值 | `/PNP/sso/bridge?...`（站內路徑） | `https://localhost:7280/connect/authorize/bridge-callback` |
| 檢查方式 | 只允許站內相對路徑 | 白名單逐字比對 |

可以想成**兩層信封**：

    ReturnUrl = /PNP/sso/bridge?return_url=https://localhost:7280/...&nonce=...
                └────────────── 外層：登入後回到 bridge ──────────────┘
                                └──── 內層：bridge 之後去 Authorization Server ────┘

使用者已經登入時，只會看到 `return_url`；只有未登入時，才會被包進 `ReturnUrl`。

---

## Q2：`return_url` 是自己寫的，那 `ReturnUrl` 是誰加的？

是 **ASP.NET 內建的 `FormsAuthenticationModule`**，由 `Web.config` 的這兩段設定觸發：

    <authentication mode="Forms">
      <forms loginUrl="~/Account/Login" ... />
    </authentication>

    <authorization>
      <deny users="?" />   <!-- 拒絕所有未登入的使用者 -->
    </authorization>

請求在進到 MVC 之前，會先經過這幾個 HTTP 模組：

    GET /PNP/sso/bridge?return_url=...&nonce=...（沒有 .ASPXAUTH）
      ① FormsAuthenticationModule：沒有登入 cookie → 未登入
      ② UrlAuthorizationModule：<deny users="?" /> → 回應設成 401
      ③ FormsAuthenticationModule：看到 401 → 改成 302 導向 loginUrl
           並自動加上 ?ReturnUrl=<原本的網址>        ← ReturnUrl 是在這裡加的
      ※ SsoBridgeController 完全沒有被執行

`ReturnUrl` 這個名稱是 ASP.NET 固定的約定：「被擋下時記住原本要去哪，登入後再回去」。

> 延伸：伺服器對伺服器的內部 API 如果要回 401，記得設定 `Response.SuppressFormsAuthenticationRedirect = true`，否則 ③ 會把你的 401 改成 302 導向登入頁。

---

## Q3：為什麼 `ReturnUrl` 裡會出現 `%253A` 這種東西？

因為**編碼了兩層**：

| 層次 | 內容 |
|---|---|
| 原本的網址（`return_url` 的值已編碼一次） | `/PNP/sso/bridge?return_url=https%3A%2F%2Flocalhost%3A7280%2F...&nonce=...` |
| 放進 `ReturnUrl` 時再編碼一次（`%` → `%25`） | `%2fPNP%2fsso%2fbridge%3freturn_url%3dhttps%253A%252F%252F...` |
| 讀取 `Request.QueryString["ReturnUrl"]`（自動解一次） | 回到第一列，`return_url` 的值**仍是編碼狀態** |

這是正確的。也因為內層仍是編碼狀態，既有「`ReturnUrl` 不可含 `//`」的檢查，不會被 `https://` 誤擋（此時還是 `https%3A%2F%2F`）。

---

## Q4：登入頁網址後面為什麼又多一份 `return_url`、`nonce`？

這也是 Forms 驗證的行為：導向登入頁時，除了把原本的網址放進 `ReturnUrl`，還會把**原本的 query string 參數**附加在登入頁網址後面。

登入頁只讀 `ReturnUrl`，這些附加的參數**沒有任何作用**，可以忽略。真正有用的 `return_url`，是包在 `ReturnUrl` **裡面**的那一個。

---

## Q5：登入成功後，怎麼回到 bridge？

既有的登入程式為了避免開放轉址，刻意**不直接** `Redirect(returnUrl)`，而是導到首頁：

    // 使用 RedirectToAction 固定導向，完全切斷 QueryString 污染鏈
    return RedirectToAction("Index", "Home", new { returnUrl = returnUrl });

結果就是：未登入的使用者登入後停在首頁，SSO 流程中斷。

解法是**只對 `/sso/bridge` 開例外，而且不轉送原字串**：

1. `returnUrl` 的路徑必須**正好是** `<應用程式路徑>/sso/bridge`（IIS 路徑不分大小寫，要用 `OrdinalIgnoreCase`；本例登入頁是 `/Pnp`，ReturnUrl 是 `/PNP`）
2. query string 只能有 `return_url`、`nonce` 兩個參數，各出現一次，格式符合 Regex
3. 用白名單**重新組成**導向網址（路徑固定、參數重新編碼）
4. `return_url` 是否允許，bridge 端還會用白名單逐字比對一次

其他所有登入情境維持原本的行為。

---

## 重點整理

- `ReturnUrl`：**ASP.NET 框架**加的，負責「登入後回到站內哪一頁」。
- `return_url`：**自己的 SSO 協定**定義的，負責「bridge 之後回到 Authorization Server 的哪個網址」。
- 未登入時，`return_url` 會被**包在** `ReturnUrl` **裡面**，所以會看到雙重編碼。
- 登入頁網址後面重複出現的參數，是 Forms 驗證附加的，沒有作用。
- 要讓登入後回到 bridge，不要直接轉送 `ReturnUrl`；只對特定路徑開例外，並以白名單重組 query string。

---

