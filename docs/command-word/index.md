# Introduction

Laravel Command Word Manager is a practical Laravel extension package designed to facilitate easy communication between plugins (independent functional modules). By using this package, you can efficiently organize and manage interactions among plugins, enhancing the overall synergy of your application.

- [https://github.com/fresns/cmd-word-manager](https://github.com/fresns/cmd-word-manager)

## Installation

```sh
composer require fresns/cmd-word-manager
```

For the development of Fresns plugins, see [Command Word Development](development.md).

## Use in a Laravel project

The command word manager can also be used on its own in any Laravel project, without the plugin manager.

### 1. Generate the command word provider

```sh
# Generate to /app/Providers/CmdWordServiceProvider.php
php artisan make:cmdword-provider FooBar

# Specify the name and path, generate to /demo/FooBar/Providers/MailServiceProvider.php
php artisan make:cmdword-provider FooBar MailServiceProvider --path=Demo
```

| Parameter | Description |
| --- | --- |
| `FooBar` | `fskey`, the name used when calling: `\FresnsCmdWord::plugin('FooBar')` |
| `MailServiceProvider` | Provider name, the default is `CmdWordServiceProvider` |
| `--path` | Directory relative to the project root. The namespace is generated from the path and `fskey` |

### 2. Register the provider

Laravel 11 and later, in `/bootstrap/providers.php`:

```php
return [
    App\Providers\AppServiceProvider::class,
    App\Providers\CmdWordServiceProvider::class,
];
```

Laravel 9 and 10, in the `providers` array of `/config/app.php`:

```php
'providers' => [
    // ...
    App\Providers\CmdWordServiceProvider::class,
],
```

### 3. Add command words

Add the mapping in `$cmdWordsMap` of the provider, see [Mapping](development.md#mapping).

## View

View all registered plugins and the plugin registration command word.

```php
\FresnsCmdWord::all();
```

Return value

```php
[
    'FresnsEmail' => [
        'sendEmail' => [
            'fskey' => 'FresnsEmail',
            'type' => 'new', // Type: new (instance method) or static (static method)
            'cmd_word' => 'sendEmail',
            'provider' => ['Plugins\FresnsEmail\Services\CmdWordService', 'sendEmail'],
        ],
    ],
]
```
