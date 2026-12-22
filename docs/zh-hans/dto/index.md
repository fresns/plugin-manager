# 介绍

数据传输对象（Data Transfer Object）扩展包，用于轻松生成数据规则和检查传输数据。与 Laravel 项目一起工作。

- [https://github.com/fresns/dto](https://github.com/fresns/dto)

## 安装

要求 PHP 8.0 或更高版本。

```sh
composer require fresns/dto
```

## 生成 DTO

- 生成一个新的 DTO（路径：`/app/DTO/`）

```sh
php artisan make:dto BaseDTO
```

- 生成一个新的 DTO（到指定路径）

```sh
php artisan make:dto BaseDTO --path /app/Fresns/Panel
```

路径相对于项目根目录，命名空间会根据路径自动生成：

| 路径 | 命名空间 |
| --- | --- |
| 不指定 | `App\DTO` |
| `/app/Fresns/Panel` | `App\Fresns\Panel` |
| `/domain/order` | `Domain\Order` |

::: tip 提示
如果是 `app` 以外的目录，请确认已在 `composer.json` 的 `autoload.psr-4` 中配置对应的命名空间。
:::

## 使用

### 定义规则

在 `rules()` 中声明全部参数和对应的验证规则。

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

### 创建和读取

```php
use App\DTO\SendEmailDTO;

$dto = new SendEmailDTO([
    'email' => 'demo@example.com',
    'title' => 'Hello',
    'foo' => 'bar', // 未在 rules() 中声明，会被忽略
]);

$dto->email; // demo@example.com
$dto->type; // null, 已声明但没有传参
$dto->type ?? 1; // 1, 可以用 ?? 设置默认值
$dto->toArray(); // ['email' => 'demo@example.com', 'title' => 'Hello']
```

::: warning 注意
请只读取 `rules()` 中声明过的参数。读取未声明的参数时，期望返回 JSON 的请求会抛出异常，其他情况返回 `null`。
:::

### 数据来源

| 用法 | 数据 |
| --- | --- |
| `new SendEmailDTO($data)` | 使用传入的数据，空数组也不例外 |
| `new SendEmailDTO()` | 使用当前请求的全部参数，等同于 `request()->all()` |

### 验证失败

验证失败时会抛出 `Fresns\DTO\Exceptions\ResponseException` 异常，异常信息为第一条错误提示。无论哪种请求类型都会抛出，命令行和队列中同样如此。

如果没有捕获该异常，将输出以下内容：

```json
{
    "code": 10000,
    "message": "The email field must be a valid email address.",
    "data": null
}
```

在[命令字](../command-word/development.md)中使用 DTO 时，命令字管理器会处理该异常，调用方得到的错误码为 `21005`。

### 跳过验证

第二个参数传 `false` 即可跳过验证，未声明的参数仍然会被忽略。

```php
$dto = new SendEmailDTO($data, false);
```

### 转换参数

- `set{Name}Attribute($value)`：写入时转换参数值，保存的是方法的返回值。
- `get{Name}Attribute()`：读取时自定义参数值，也可以用来增加 `rules()` 中没有声明的参数。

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

    // 嵌套 DTO，$dto->user 是 UserDTO 实例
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

`toArray()` 会把嵌套的 DTO 一并转换为数组，但不包含 `get{Name}Attribute()` 增加的参数。

### 方法

| 方法 | 说明 |
| --- | --- |
| `toArray()` | 获取全部已声明的参数 |
| `getItem('user.name', $default)` | 获取指定参数，数组支持用「点」语法取值 |
| `getOrigin()` | 获取原始数据，包括未声明的参数 |
| `isEmpty()` | 原始数据的值是否全部为空（`null`、`''`、`0`、`false`、`[]`） |

## 参考

请参阅 Laravel 文档，了解可用于验证的规则。

- [https://laravel.com/docs/9.x/validation#available-validation-rules](https://laravel.com/docs/9.x/validation#available-validation-rules)
- [https://laravel.com/docs/10.x/validation#available-validation-rules](https://laravel.com/docs/10.x/validation#available-validation-rules)
- [https://laravel.com/docs/11.x/validation#available-validation-rules](https://laravel.com/docs/11.x/validation#available-validation-rules)
- [https://laravel.com/docs/12.x/validation#available-validation-rules](https://laravel.com/docs/12.x/validation#available-validation-rules)
- [https://laravel.com/docs/13.x/validation#available-validation-rules](https://laravel.com/docs/13.x/validation#available-validation-rules)
