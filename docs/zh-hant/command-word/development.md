# 指令字開發

外掛作為一個獨立功能模組，從系統設計和業務封裝的角度，採用的是「[指令字](https://github.com/fresns/cmd-word-manager)」作為通訊模式，即一個外掛模組包含多個指令字，外部透過指令字方式來呼叫外掛的功能。外掛與主程式之間，外掛與外掛之間，皆透過指令字通訊。

## 產生

```sh
fresns make:cmdword-provider
```

進入外掛目錄，執行產生「指令字提供者」檔案 `/app/Providers/CmdWordServiceProvider.php` 和「指令字服務」檔案 `/app/Services/CmdWordService.php`。

## 註冊

產生的服務提供者會自動加入 `plugin.json` 檔案的 `providers` 陣列參數中，如果沒有，請自行加入。

```json
{
    // 在 plugin.json 檔案中找到 providers
    "providers": [
        "Plugins\\DemoPlugin\\Providers\\CmdWordServiceProvider"
    ]
}
```

## 對應

在指令字提供者檔案 `/plugins/DemoPlugin/app/Providers/CmdWordServiceProvider.php` 的屬性裡 `$cmdWordsMap` 中，新增指令字映射配置。

```php
<?php

namespace Plugins\DemoPlugin\Providers;

use Fresns\CmdWordManager\Contracts\CmdWordProviderContract;
use Fresns\CmdWordManager\Traits\CmdWordProviderTrait;
use Illuminate\Support\ServiceProvider;
use Plugins\DemoPlugin\Models\SendCode;
use Plugins\DemoPlugin\Services\CheckCode;
use Plugins\DemoPlugin\Services\SendEmail;

class CmdWordServiceProvider extends ServiceProvider implements CmdWordProviderContract
{
    use CmdWordProviderTrait;

    protected $fsKeyName = 'DemoPlugin';

    protected $cmdWordsMap = [
        ['word' => 'sendCode', 'provider' => [SendCode::class, 'handleSendCode']],
        ['word' => 'checkCode', 'provider' => [CheckCode::class, 'handleCheckCode']],
        ['word' => 'sendEmail', 'provider' => [SendEmail::class, 'handleSendEmail']],
    ];

    public function register(): void
    {
        $this->registerCmdWordProvider();
    }
}
```

每個指令字由兩個參數組成：

- `word`：指令字名稱，即呼叫時的方法名
- `provider`：處理指令字的類別和方法，支援實例方法和靜態方法

::: tip 提示
- 處理類別會在首次呼叫指令字時由 Laravel 服務容器實例化，因此可以透過建構函式注入依賴。
- 指令字名稱不能與服務提供者的公開方法同名，例如 `register`、`boot`、`commands`、`all`、`get`、`add`、`remove`，否則呼叫的是服務提供者自身的方法，而不是指令字。
:::

## 處理

處理方法會收到呼叫方傳入的參數，建議使用 [DTO](../dto/) 驗證參數。驗證失敗時，呼叫方會自動得到錯誤碼 `21005`，無需額外處理。

```php
<?php

namespace Plugins\DemoPlugin\Services;

use Plugins\DemoPlugin\DTO\SendEmailDTO;

class SendEmail
{
    public function handleSendEmail(array $wordBody)
    {
        $dtoWordBody = new SendEmailDTO($wordBody);

        $email = $dtoWordBody->email;

        <...>
    }
}
```

## 輸出

輸出必須是包含 `code` 和 `message` 的陣列，且 `code` 為整數，否則呼叫方會得到錯誤碼 `21007`；如果沒有返回任何內容，則得到錯誤碼 `21004`。

### 處理成功時輸出

```php
public function handleSendCode(array $wordBody)
{
    <...>

    return [
        'code' => 0, // 錯誤碼，成功為 0
        'message' => 'success',
        'data' => [
            // 處理結果數據
        ]
    ];
}
```

### 處理失敗時輸出

```php
public function handleSendCode(array $wordBody)
{
    <...>

    return [
        'code' => 21005, // 錯誤碼
        'message' => '指令字請求參數錯誤', // 錯誤描述
        'data' => [
            // 錯誤數據
        ]
    ];
}
```

### 快捷輸出

引用 `CmdWordResponseTrait` 後，可以使用 `success()` 和 `failure()` 輸出結果。

```php
use Fresns\CmdWordManager\Traits\CmdWordResponseTrait;

class SendCode
{
    use CmdWordResponseTrait;

    public function handleSendCode(array $wordBody)
    {
        <...>

        if ($error) {
            return $this->failure(21009, 'Failed to send', $errorData); // 錯誤碼、錯誤描述、錯誤數據
        }

        return $this->success([
            // 處理結果數據
        ]);
    }
}
```

## 使用

每次修改 `plugin.json` 配置訊息，需要重啟外掛，以便套用最新配置。
