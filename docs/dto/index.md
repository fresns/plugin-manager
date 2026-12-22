# Introduction

**Data Transfer Object** extension package for easy generation of data rules and inspection of transfer data. Works with **Laravel** projects.

- [https://github.com/fresns/dto](https://github.com/fresns/dto)

## Installation

Requires PHP 8.0 or higher. To install through Composer, run the following command:

```sh
composer require fresns/dto
```

## Generate DTO

- Generate a new DTO (path: `/app/DTO/`)

```sh
php artisan make:dto BaseDTO
```

- Generate a new DTO (to the specified path)

```sh
php artisan make:dto BaseDTO --path /app/Fresns/Panel
```

The path is relative to the project root directory, and the namespace is generated from it:

| Path | Namespace |
| --- | --- |
| Not specified | `App\DTO` |
| `/app/Fresns/Panel` | `App\Fresns\Panel` |
| `/domain/order` | `Domain\Order` |

::: tip
For directories outside `app`, make sure that the namespace is configured in `autoload.psr-4` of `composer.json`.
:::

## Usage

### Define rules

Declare all parameters and their validation rules in `rules()`.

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

### Create and read

```php
use App\DTO\SendEmailDTO;

$dto = new SendEmailDTO([
    'email' => 'demo@example.com',
    'title' => 'Hello',
    'foo' => 'bar', // Not declared in rules(), it will be ignored
]);

$dto->email; // demo@example.com
$dto->type; // null, declared but not passed
$dto->type ?? 1; // 1, a default value can be set with ??
$dto->toArray(); // ['email' => 'demo@example.com', 'title' => 'Hello']
```

::: warning
Only read parameters declared in `rules()`. Reading an undeclared parameter throws an exception in requests that expect JSON, and returns `null` otherwise.
:::

### Data source

| Usage | Data |
| --- | --- |
| `new SendEmailDTO($data)` | The data passed in, even if it is an empty array |
| `new SendEmailDTO()` | All input of the current request, same as `request()->all()` |

### Validation failure

When validation fails, `Fresns\DTO\Exceptions\ResponseException` is thrown with the first error message, regardless of the request type. This also applies to commands and queues.

If the exception is not caught, the following content is returned:

```json
{
    "code": 10000,
    "message": "The email field must be a valid email address.",
    "data": null
}
```

When a DTO is used in a [command word](../command-word/development.md), the exception is handled by the command word manager and the caller gets the error code `21005`.

### Skip validation

Pass `false` as the second parameter. Undeclared parameters are still ignored.

```php
$dto = new SendEmailDTO($data, false);
```

### Convert parameters

- `set{Name}Attribute($value)`: Convert the value when it is written. The return value is saved.
- `get{Name}Attribute()`: Customize the value when it is read. It can also be used to add a parameter that is not declared in `rules()`.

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

    // Nested DTO, $dto->user is an instance of UserDTO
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

`toArray()` also converts nested DTOs to arrays. Values added by `get{Name}Attribute()` are not included.

### Methods

| Method | Description |
| --- | --- |
| `toArray()` | Get all declared parameters |
| `getItem('user.name', $default)` | Get the specified parameter, supports dot notation for arrays |
| `getOrigin()` | Get the original data, including undeclared parameters |
| `isEmpty()` | Whether all original values are empty (`null`, `''`, `0`, `false`, `[]`) |

## Reference

See the Laravel documentation for the rules that can be used for validation.

- [https://laravel.com/docs/9.x/validation#available-validation-rules](https://laravel.com/docs/9.x/validation#available-validation-rules)
- [https://laravel.com/docs/10.x/validation#available-validation-rules](https://laravel.com/docs/10.x/validation#available-validation-rules)
- [https://laravel.com/docs/11.x/validation#available-validation-rules](https://laravel.com/docs/11.x/validation#available-validation-rules)
- [https://laravel.com/docs/12.x/validation#available-validation-rules](https://laravel.com/docs/12.x/validation#available-validation-rules)
- [https://laravel.com/docs/13.x/validation#available-validation-rules](https://laravel.com/docs/13.x/validation#available-validation-rules)
