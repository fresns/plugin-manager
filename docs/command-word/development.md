# Command Word Development

As an independent functional module, the plug-in adopts "[command word](https://github.com/fresns/cmd-word-manager)" as the communication mode from the perspective of system design and business encapsulation, that is, a plug-in module includes multiple command words, and the functions of the plug-in are externally called through the command word mode. Plug-ins communicate with the main program and plug-ins through command words.

## Make

```sh
fresns make:cmdword-provider
```

Go to the plug-in directory and execute to generate the command word provider file `/app/Providers/CmdWordServiceProvider.php` and the command word service file `/app/Services/CmdWordService.php`.

## Register

The generated service provider is automatically added to the `providers` array parameter in the `plugin.json` file. If it is not there, please add it yourself.

```json
{
    // In the plugin.json file, find the providers
    "providers": [
        "Plugins\\DemoPlugin\\Providers\\CmdWordServiceProvider"
    ]
}
```

## Mapping

In the properties of the command word provider file `/plugins/DemoPlugin/app/Providers/CmdWordServiceProvider.php`, in `$cmdWordsMap`, add the command word mapping config.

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

Each command word consists of two parameters:

- `word`: Command word name, the method name used when calling
- `provider`: Class and method that handle the command word, both instance methods and static methods are supported

::: tip
- The class is instantiated by the Laravel service container when the command word is called for the first time, so dependencies can be injected through the constructor.
- The command word name cannot be the same as a public method of the service provider, such as `register`, `boot`, `commands`, `all`, `get`, `add`, `remove`. Otherwise the method of the service provider is called instead of the command word.
:::

## Processing

The method receives the parameters passed by the caller. It is recommended to use a [DTO](../dto/) to validate them. When validation fails, the caller automatically gets the error code `21005`, no additional processing is required.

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

## Output

The output must be an array containing `code` and `message`, and `code` must be an integer. Otherwise the caller gets the error code `21007`, or `21004` if nothing is returned.

### Output on successful processing

```php
public function handleSendCode(array $wordBody)
{
    <...>

    return [
        'code' => 0, // Status Code, success is 0
        'message' => 'success',
        'data' => [
            // Processing result data
        ]
    ];
}
```

### Output on processing failure

```php
public function handleSendCode(array $wordBody)
{
    <...>

    return [
        'code' => 21005, // Error Code
        'message' => 'Command word request parameter error', // Error Description
        'data' => [
            // Wrong data
        ]
    ];
}
```

### Quick output

With `CmdWordResponseTrait`, you can use `success()` and `failure()` to output the result.

```php
use Fresns\CmdWordManager\Traits\CmdWordResponseTrait;

class SendCode
{
    use CmdWordResponseTrait;

    public function handleSendCode(array $wordBody)
    {
        <...>

        if ($error) {
            return $this->failure(21009, 'Failed to send', $errorData); // Error code, error description, wrong data
        }

        return $this->success([
            // Processing result data
        ]);
    }
}
```

## Using

Each time you change the `plugin.json` configuration information, you will need to restart the plugin to apply the latest configuration.
