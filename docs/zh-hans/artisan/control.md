# 控制指令

## 解压插件包

将插件文件解压到 `/plugins/` 目录，最终目录为 `/plugins/{fskey}/`。

```sh
fresns plugin:unzip /www/wwwroot/fresns/storage/plugins/downloads/123e4567-e89b-12d3-a456-426614174000.zip
```

或者

```sh
php artisan plugin:unzip /www/wwwroot/fresns/storage/plugins/downloads/123e4567-e89b-12d3-a456-426614174000.zip
```

## 发布插件

发布插件 `DemoPlugin` 的静态资源。

```sh
fresns plugin:publish
```

或者

```sh
php artisan plugin:publish DemoPlugin
```

- 将 `/plugins/DemoPlugin/resources/assets/` 分发到网站目录 `/public/assets/DemoPlugin/`

## 撤销插件

撤销发布插件 `DemoPlugin` 的静态资源。

```sh
fresns plugin:unpublish
```

或者

```sh
php artisan plugin:unpublish DemoPlugin
```

- 删除网站目录 `/public/assets/DemoPlugin/`

## 更新插件 Composer 依赖

更新所有插件的 Composer 依赖包。

```sh
fresns plugin:composer-update
```

或者

```sh
php artisan plugin:composer-update
```

## 执行插件 Migrate

执行指定插件的数据库迁移，不指定插件时执行所有插件的迁移。

```sh
fresns plugin:migrate
```

或者

```sh
php artisan plugin:migrate DemoPlugin
```

## 回滚插件 Migrate

回滚指定插件的数据库迁移，不指定插件时回滚所有插件的迁移。

```sh
fresns plugin:migrate-rollback
```

或者

```sh
php artisan plugin:migrate-rollback DemoPlugin
```

## 刷新插件 Migrate

刷新指定插件的数据库迁移，不指定插件时刷新所有插件的迁移。

```sh
fresns plugin:migrate-refresh
```

或者

```sh
php artisan plugin:migrate-refresh DemoPlugin
```

## 重置插件 Migrate

重置指定插件的数据库迁移，不指定插件时重置所有插件的迁移。

```sh
fresns plugin:migrate-reset
```

或者

```sh
php artisan plugin:migrate-reset DemoPlugin
```

## 执行插件 Seed

执行指定插件的数据填充，不指定插件时执行所有插件的数据填充。

```sh
fresns plugin:seed
```

或者

```sh
php artisan plugin:seed DemoPlugin
```

## 安装插件

依次执行 `plugin:unzip`、`plugin:composer-update`、`plugin:migrate`、`plugin:publish` 指令。

```sh
fresns plugin:install /www/wwwroot/fresns/storage/plugins/123e4567-e89b-12d3-a456-426614174000.zip
```

或者

```sh
php artisan plugin:install /www/wwwroot/fresns/storage/plugins/123e4567-e89b-12d3-a456-426614174000.zip
```

`plugin:publish` 文件分发和入库在最后执行，如果为升级插件，可在入库前，获取数据库旧信息判断插件是否存在以及旧版本号。如果插件有跨版本特殊安装处理，可凭此判断新版和旧版之间的差距。

## 卸载插件

卸载插件，并选择是否清除插件的数据。

```sh
# 保留数据
fresns plugin:uninstall

# 清除数据
fresns plugin:uninstall --cleardata=true
```

或者

```sh
# 保留数据
php artisan plugin:uninstall DemoPlugin

# 清除数据
php artisan plugin:uninstall DemoPlugin --cleardata=true
```

::: warning 注意
默认保留数据。在 v3.4.0 及更早版本中，`--cleardata=false` 也会清除数据，需要保留数据时请不要传该选项。
:::

- 物理删除 `/plugins/DemoPlugin/` 文件夹。
- 物理删除 `/public/assets/DemoPlugin/` 文件夹。
- 移除插件的 Composer 依赖包（如果主程序或其他插件正在使用则跳过）
- 逻辑删除 `plugins` 表中 `fskey` 为 `DemoPlugin` 的记录。
