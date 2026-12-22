# 介紹

數據傳輸對象（Data Transfer Object）擴充包，用於輕鬆生成數據規則和檢查傳輸數據。與 Laravel 項目一起工作。

- [https://github.com/fresns/dto](https://github.com/fresns/dto)

## 安裝

要求 PHP 8.0 或更高版本。

```sh
composer require fresns/dto
```

## 產生 DTO

- 產生一個新的 DTO（路徑：`/app/DTO/`）

```sh
php artisan make:dto BaseDTO
```

- 產生一個新的 DTO（到指定路徑）

```sh
php artisan make:dto BaseDTO --path /app/Fresns/Panel
```

路徑相對於專案根目錄，命名空間會根據路徑自動產生：

| 路徑 | 命名空間 |
| --- | --- |
| 不指定 | `App\DTO` |
| `/app/Fresns/Panel` | `App\Fresns\Panel` |
| `/domain/order` | `Domain\Order` |

::: tip 提示
如果是 `app` 以外的目錄，請確認已在 `composer.json` 的 `autoload.psr-4` 中配置對應的命名空間。
:::

## 使用

### 定義規則

在 `rules()` 中宣告全部參數和對應的驗證規則。

```php
<?php

namespace App\DTO;

use Fresns\DTO\DTO;

/**
 * @property string $email
 * @property string $title
 * @property int|null $type
 */
class SendEmailDTO extends DTO
{
    public function rules(): array
    {
        return [
            'email' => ['required', 'email'],
            'title' => ['required', 'string', 'max:64'],
            'type' => ['nullable', 'integer'],
        ];
    }
}
```

### 建立和讀取

```php
use App\DTO\SendEmailDTO;

$dto = new SendEmailDTO([
    'email' => 'demo@example.com',
    'title' => 'Hello',
    'foo' => 'bar', // 未在 rules() 中宣告，會被忽略
]);

$dto->email; // demo@example.com
$dto->type; // null, 已宣告但沒有傳參
$dto->type ?? 1; // 1, 可以用 ?? 設定預設值
$dto->toArray(); // ['email' => 'demo@example.com', 'title' => 'Hello']
```

::: warning 注意
請只讀取 `rules()` 中宣告過的參數。讀取未宣告的參數時，期望返回 JSON 的請求會拋出異常，其他情況返回 `null`。
:::

### 數據來源

| 用法 | 數據 |
| --- | --- |
| `new SendEmailDTO($data)` | 使用傳入的數據，空陣列也不例外 |
| `new SendEmailDTO()` | 使用當前請求的全部參數，等同於 `request()->all()` |

### 驗證失敗

驗證失敗時會拋出 `Fresns\DTO\Exceptions\ResponseException` 異常，異常訊息為第一條錯誤提示。無論哪種請求類型都會拋出，命令列和佇列中同樣如此。

如果沒有捕獲該異常，將輸出以下內容：

```json
{
    "code": 10000,
    "message": "The email field must be a valid email address.",
    "data": null
}
```

在[指令字](../command-word/development.md)中使用 DTO 時，指令字管理器會處理該異常，呼叫方得到的錯誤碼為 `21005`。

### 跳過驗證

第二個參數傳 `false` 即可跳過驗證，未宣告的參數仍然會被忽略。

```php
$dto = new SendEmailDTO($data, false);
```

### 轉換參數

- `set{Name}Attribute($value)`：寫入時轉換參數值，保存的是方法的返回值。
- `get{Name}Attribute()`：讀取時自訂參數值，也可以用來增加 `rules()` 中沒有宣告的參數。

```php
class OrderDTO extends DTO
{
    public function rules(): array
    {
        return [
            'currency' => ['required', 'string'],
            'amount' => ['required', 'integer'],
            'user' => ['required', 'array'],
        ];
    }

    // 巢狀 DTO，$dto->user 是 UserDTO 實例
    public function setUserAttribute(array $user): UserDTO
    {
        return new UserDTO($user);
    }

    // $dto->amountText
    public function getAmountTextAttribute(): string
    {
        return $this->currency.' '.$this->amount;
    }
}
```

`toArray()` 會把巢狀的 DTO 一併轉換為陣列，但不包含 `get{Name}Attribute()` 增加的參數。

### 方法

| 方法 | 說明 |
| --- | --- |
| `toArray()` | 取得全部已宣告的參數 |
| `getItem('user.name', $default)` | 取得指定參數，陣列支援用「點」語法取值 |
| `getOrigin()` | 取得原始數據，包括未宣告的參數 |
| `isEmpty()` | 原始數據的值是否全部為空（`null`、`''`、`0`、`false`、`[]`） |

## 參考

請參閱 Laravel 文件，了解可用於驗證的規則。

- [https://laravel.com/docs/9.x/validation#available-validation-rules](https://laravel.com/docs/9.x/validation#available-validation-rules)
- [https://laravel.com/docs/10.x/validation#available-validation-rules](https://laravel.com/docs/10.x/validation#available-validation-rules)
- [https://laravel.com/docs/11.x/validation#available-validation-rules](https://laravel.com/docs/11.x/validation#available-validation-rules)
- [https://laravel.com/docs/12.x/validation#available-validation-rules](https://laravel.com/docs/12.x/validation#available-validation-rules)
- [https://laravel.com/docs/13.x/validation#available-validation-rules](https://laravel.com/docs/13.x/validation#available-validation-rules)
