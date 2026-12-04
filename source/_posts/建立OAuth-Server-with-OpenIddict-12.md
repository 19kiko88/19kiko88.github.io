---
title: 建立OAuth Server with OpenIddict(12)
date: 2026-12-04 14:32:12
password: 7533967
categories:
  - 後端開發
tags:
  - OAuth
  - OpenIddict
---
##### 接續上一篇...
- OAuth repo：開發環境的註冊檔改成可設定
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