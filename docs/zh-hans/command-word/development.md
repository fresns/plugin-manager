# 命令字开发

插件作为一个独立功能模块，从系统设计和业务封装的角度，采用的是「[命令字](https://github.com/fresns/cmd-word-manager)」作为通讯模式，即一个插件模块包括多个命令字，外部通过命令字方式来调用插件的功能。插件与主程序之间，插件与插件之间，均通过命令字通讯。

## 生成

```sh
fresns make:cmdword-provider
```

进入插件目录，执行生成「命令字提供者」文件 `/app/Providers/CmdWordServiceProvider.php` 和「命令字服务」文件 `/app/Services/CmdWordService.php`。

## 注册

生成的服务提供者会自动添加到 `plugin.json` 文件的 `providers` 数组参数中，如果没有，请自行添加。

```json
{
    // 在 plugin.json 文件中找到 providers
    "providers": [
        "Plugins\\DemoPlugin\\Providers\\CmdWordServiceProvider"
    ]
}
```

## 映射

在命令字提供者文件 `/plugins/DemoPlugin/app/Providers/CmdWordServiceProvider.php` 的属性里 `$cmdWordsMap` 中，添加命令字映射配置。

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

每个命令字由两个参数组成：

- `word`：命令字名称，即调用时的方法名
- `provider`：处理命令字的类和方法，支持实例方法和静态方法

::: tip 提示
- 处理类会在首次调用命令字时由 Laravel 服务容器实例化，因此可以通过构造函数注入依赖。
- 命令字名称不能与服务提供者的公开方法同名，例如 `register`、`boot`、`commands`、`all`、`get`、`add`、`remove`，否则调用的是服务提供者自身的方法，而不是命令字。
:::

## 处理

处理方法会收到调用方传入的参数，建议使用 [DTO](../dto/) 验证参数。验证失败时，调用方会自动得到错误码 `21005`，无需额外处理。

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

## 输出

输出必须是包含 `code` 和 `message` 的数组，且 `code` 为整数，否则调用方会得到错误码 `21007`；如果没有返回任何内容，则得到错误码 `21004`。

### 处理成功时输出

```php
public function handleSendCode(array $wordBody)
{
    <...>

    return [
        'code' => 0, // 错误码，成功为 0
        'message' => 'success',
        'data' => [
            // 处理结果数据
        ]
    ];
}
```

### 处理失败时输出

```php
public function handleSendCode(array $wordBody)
{
    <...>

    return [
        'code' => 21005, // 错误码
        'message' => '命令字请求参数错误', // 错误描述
        'data' => [
            // 错误数据
        ]
    ];
}
```

### 快捷输出

引用 `CmdWordResponseTrait` 后，可以使用 `success()` 和 `failure()` 输出结果。

```php
use Fresns\CmdWordManager\Traits\CmdWordResponseTrait;

class SendCode
{
    use CmdWordResponseTrait;

    public function handleSendCode(array $wordBody)
    {
        <...>

        if ($error) {
            return $this->failure(21009, 'Failed to send', $errorData); // 错误码、错误描述、错误数据
        }

        return $this->success([
            // 处理结果数据
        ]);
    }
}
```

## 使用

每次修改 `plugin.json` 配置信息，需要重启插件，以便应用最新配置。
