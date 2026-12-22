# 介紹

Laravel 指令字管理器是一個實用的 Laravel 擴充包，旨在幫助外掛（獨立功能模組）之間輕鬆實現通信。通過使用此擴充包，您可以更高效地組織和管理外掛之間的交互，提升整體應用的協同效果。

- [https://github.com/fresns/cmd-word-manager](https://github.com/fresns/cmd-word-manager)

## 安裝

```sh
composer require fresns/cmd-word-manager
```

如果是開發 Fresns 外掛，請閱讀[指令字開發](development.md)。

## 在 Laravel 專案中使用

指令字管理器也可以脫離外掛管理器，單獨在任意 Laravel 專案中使用。

### 1、產生指令字提供者

```sh
# 產生到 /app/Providers/CmdWordServiceProvider.php
php artisan make:cmdword-provider FooBar

# 指定名稱和路徑，產生到 /demo/FooBar/Providers/MailServiceProvider.php
php artisan make:cmdword-provider FooBar MailServiceProvider --path=Demo
```

| 參數 | 說明 |
| --- | --- |
| `FooBar` | `fskey`，即呼叫時使用的名稱：`\FresnsCmdWord::plugin('FooBar')` |
| `MailServiceProvider` | 提供者名稱，預設為 `CmdWordServiceProvider` |
| `--path` | 相對於專案根目錄的目錄，命名空間會根據路徑和 `fskey` 自動產生 |

### 2、註冊提供者

Laravel 11 及以上版本，在 `/bootstrap/providers.php` 中新增：

```php
return [
    App\Providers\AppServiceProvider::class,
    App\Providers\CmdWordServiceProvider::class,
];
```

Laravel 9 和 10，在 `/config/app.php` 的 `providers` 陣列中新增：

```php
'providers' => [
    // ...
    App\Providers\CmdWordServiceProvider::class,
],
```

### 3、新增指令字

在提供者的 `$cmdWordsMap` 屬性中新增映射配置，參見[對應](development.md#對應)。

## 查看

查看所有註冊的外掛，以及外掛註冊的指令字。

```php
\FresnsCmdWord::all();
```

返回結果

```php
[
    'FresnsEmail' => [
        'sendEmail' => [
            'fskey' => 'FresnsEmail',
            'type' => 'new', // 類型：new 為實例方法，static 為靜態方法
            'cmd_word' => 'sendEmail',
            'provider' => ['Plugins\FresnsEmail\Services\CmdWordService', 'sendEmail'],
        ],
    ],
]
```
