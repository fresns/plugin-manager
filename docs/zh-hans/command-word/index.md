# 介绍

Laravel 命令字管理器是一个实用的 Laravel 扩展包，旨在帮助插件（独立功能模块）之间轻松实现通信。通过使用此扩展包，您可以更高效地组织和管理插件之间的交互，提升整体应用的协同效果。

- [https://github.com/fresns/cmd-word-manager](https://github.com/fresns/cmd-word-manager)

## 安装

```sh
composer require fresns/cmd-word-manager
```

如果是开发 Fresns 插件，请阅读[命令字开发](development.md)。

## 在 Laravel 项目中使用

命令字管理器也可以脱离插件管理器，单独在任意 Laravel 项目中使用。

### 1、生成命令字提供者

```sh
# 生成到 /app/Providers/CmdWordServiceProvider.php
php artisan make:cmdword-provider FooBar

# 指定名称和路径，生成到 /demo/FooBar/Providers/MailServiceProvider.php
php artisan make:cmdword-provider FooBar MailServiceProvider --path=Demo
```

| 参数 | 说明 |
| --- | --- |
| `FooBar` | `fskey`，即调用时使用的名称：`\FresnsCmdWord::plugin('FooBar')` |
| `MailServiceProvider` | 提供者名称，默认为 `CmdWordServiceProvider` |
| `--path` | 相对于项目根目录的目录，命名空间会根据路径和 `fskey` 自动生成 |

### 2、注册提供者

Laravel 11 及以上版本，在 `/bootstrap/providers.php` 中添加：

```php
return [
    App\Providers\AppServiceProvider::class,
    App\Providers\CmdWordServiceProvider::class,
];
```

Laravel 9 和 10，在 `/config/app.php` 的 `providers` 数组中添加：

```php
'providers' => [
    // ...
    App\Providers\CmdWordServiceProvider::class,
],
```

### 3、添加命令字

在提供者的 `$cmdWordsMap` 属性中添加映射配置，参见[映射](development.md#映射)。

## 查看

查看所有注册的插件，以及插件注册的命令字。

```php
\FresnsCmdWord::all();
```

返回结果

```php
[
    'FresnsEmail' => [
        'sendEmail' => [
            'fskey' => 'FresnsEmail',
            'type' => 'new', // 类型：new 为实例方法，static 为静态方法
            'cmd_word' => 'sendEmail',
            'provider' => ['Plugins\FresnsEmail\Services\CmdWordService', 'sendEmail'],
        ],
    ],
]
```
