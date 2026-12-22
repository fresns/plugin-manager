# 控制指令

## 解壓縮外掛包到外掛目錄

將外掛檔案解壓縮到 `/plugins/` 目錄，最終目錄為 `/plugins/{fskey}/`。

```sh
fresns plugin:unzip /www/wwwroot/fresns/storage/plugins/downloads/123e4567-e89b-12d3-a456-426614174000.zip
```

或者

```sh
php artisan plugin:unzip /www/wwwroot/fresns/storage/plugins/downloads/123e4567-e89b-12d3-a456-426614174000.zip
```

## 發布外掛（分發靜態資源）

發布外掛 `DemoPlugin` 的靜態資源。

```sh
fresns plugin:publish
```

或者

```sh
php artisan plugin:publish DemoPlugin
```

- 將 `/plugins/DemoPlugin/resources/assets/` 分發到網站目錄 `/public/assets/DemoPlugin/`

## 撤銷發布（刪除靜態資源）

撤銷發布外掛 `DemoPlugin` 的靜態資源。

```sh
fresns plugin:unpublish
```

或者

```sh
php artisan plugin:unpublish DemoPlugin
```

- 刪除網站目錄 `/public/assets/DemoPlugin/`

## 更新外掛 Composer 依賴套件

更新所有外掛的 Composer 依賴套件。

```sh
fresns plugin:composer-update
```

或者

```sh
php artisan plugin:composer-update
```

## 執行外掛 Migrate

執行指定外掛的資料庫遷移，不指定外掛時執行所有外掛的遷移。

```sh
fresns plugin:migrate
```

或者

```sh
php artisan plugin:migrate DemoPlugin
```

## 復原外掛 Migrate

復原指定外掛的資料庫遷移，不指定外掛時復原所有外掛的遷移。

```sh
fresns plugin:migrate-rollback
```

或者

```sh
php artisan plugin:migrate-rollback DemoPlugin
```

## 刷新外掛 Migrate

刷新指定外掛的資料庫遷移，不指定外掛時刷新所有外掛的遷移。

```sh
fresns plugin:migrate-refresh
```

或者

```sh
php artisan plugin:migrate-refresh DemoPlugin
```

## 重置外掛 Migrate

重置指定外掛的資料庫遷移，不指定外掛時重置所有外掛的遷移。

```sh
fresns plugin:migrate-reset
```

或者

```sh
php artisan plugin:migrate-reset DemoPlugin
```

## 執行外掛 Seed

執行指定外掛的資料填充，不指定外掛時執行所有外掛的資料填充。

```sh
fresns plugin:seed
```

或者

```sh
php artisan plugin:seed DemoPlugin
```

## 安裝外掛

依序執行 `plugin:unzip`、`plugin:composer-update`、`plugin:migrate`、`plugin:publish` 指令。

```sh
fresns plugin:install /www/wwwroot/fresns/storage/plugins/123e4567-e89b-12d3-a456-426614174000.zip
```

或者

```sh
php artisan plugin:install /www/wwwroot/fresns/storage/plugins/123e4567-e89b-12d3-a456-426614174000.zip
```

`plugin:publish` 文件分發和入庫在最後執行，如果為升級外掛，可在入庫前，取得資料庫舊資訊判斷外掛是否存在以及舊版本號。如果外掛程式有跨版本特殊安裝處理，可憑此判斷新版和舊版之間的差距。

## 解除安裝外掛

解除安裝外掛，並選擇是否清除外掛的數據。

```sh
# 保留數據
fresns plugin:uninstall

# 清除數據
fresns plugin:uninstall --cleardata=true
```

或者

```sh
# 保留數據
php artisan plugin:uninstall DemoPlugin

# 清除數據
php artisan plugin:uninstall DemoPlugin --cleardata=true
```

::: warning 注意
預設保留數據。在 v3.4.0 及更早版本中，`--cleardata=false` 也會清除數據，需要保留數據時請不要傳該選項。
:::

- 物理刪除 `/plugins/DemoPlugin/` 資料夾。
- 物理刪除 `/public/assets/DemoPlugin/` 資料夾。
- 移除外掛的 Composer 依賴套件（如果主程式或其他外掛正在使用則跳過）
- 邏輯刪除 `plugins` 表中 `fskey` 為 `DemoPlugin` 的記錄。
