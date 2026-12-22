# 開發指令

## 產生外掛 Command

為指定外掛產生控制台指令。

```sh
fresns make:command CreateDemoCommand
```

## 產生外掛 Migration

為指定外掛產生資料庫遷移檔案。

```sh
fresns make:migration create_demos_table
```

## 產生外掛 Seed

為指定外掛產生資料填充類別。

```sh
fresns make:seeder DemoSeeder
```

## 產生外掛 Factory

為指定外掛產生模型工廠。

```sh
fresns make:factory FactoryName
```

## 產生外掛 Provider

為指定外掛產生服務提供者。

```sh
fresns make:provider DemoServiceProvider
```

## 產生外掛 Controller

為指定外掛產生控制器。

```sh
fresns make:controller PostsController
```

## 產生外掛 Model

為指定外掛產生模型。

```sh
fresns make:model Post
```

可選參數：

- `--migration`、`-m`：同時建立該模型的資料庫遷移檔案

## 產生外掛 Middleware

為指定外掛產生中介層。

```sh
fresns make:middleware CanReadPostsMiddleware
```

## 產生外掛 DTO

為指定外掛產生 [DTO（數據傳輸對象）](../dto/)。

```sh
fresns make:dto VerifySignDTO
```

## 產生外掛 Mail

為指定外掛產生郵件類別。

```sh
fresns make:mail SendWeeklyPostsEmail
```

## 產生外掛 Notification

為指定外掛產生通知類別。

```sh
fresns make:notification NotificationAdminOfNewComment
```

## 產生外掛 Listener

為指定外掛產生事件監聽器。可以指定要監聽的事件類別，也可以使用 `--queued` 選項產生佇列化的監聽器。

```sh
fresns make:listener NotificationUsersOfANewPost

fresns make:listener NotificationUsersOfANewPost --event=PostWasCreated

fresns make:listener NotificationUsersOfANewPost --event=PostWasCreated --queued
```

## 產生外掛 Request

為指定外掛產生表單請求類別。

```sh
fresns make:request CreatePostRequest
```

## 產生外掛 Event

為指定外掛產生事件類別。

```sh
fresns make:event BlogPostWasUpdated
```

## 產生外掛 Job

為指定外掛產生任務類別。

```sh
fresns make:job JobName

# 同步任務類別
fresns make:job JobName --sync
```

## 產生外掛 Policy

為指定外掛產生授權策略類別。

建立新外掛時預設不產生 `Policies` 目錄，可在 `plugins.php` 中修改 `paths.generator.policies` 的值。

```sh
fresns make:policy PolicyName
```

## 產生外掛 Rule

為指定外掛產生驗證規則類別。

建立新外掛時預設不產生 `Rules` 目錄，可在 `plugins.php` 中修改 `paths.generator.rules` 的值。

```sh
fresns make:rule ValidationRule
```

## 產生外掛 Resource

為指定外掛產生 API 資源類別，可以使用 `--collection` 選項產生資源集合。

建立新外掛時預設不產生 `Resources` 目錄，可在 `plugins.php` 中修改 `paths.generator.resource` 的值。

```sh
fresns make:resource PostResource

fresns make:resource PostResource --collection
```

## 產生外掛 Test

為指定外掛產生測試類別。

```sh
fresns make:test EloquentPostRepositoryTest
```

## 產生外掛任務調度提供者

為指定外掛產生任務調度提供者。

```sh
fresns make:schedule-provider
```

- 會自動加入 `plugin.json` 的 `providers` 參數中，如果沒有，請自行加入。

## 產生外掛事件服務提供者

為指定外掛產生事件服務提供者。

```sh
fresns make:event-provider
```

- 會自動加入 `plugin.json` 的 `providers` 參數中，如果沒有，請自行加入。

## 產生外掛 SQL 服務提供者

為指定外掛產生 SQL 服務提供者。

```sh
fresns make:sql-provider
```

- 會自動加入 `plugin.json` 的 `providers` 參數中，如果沒有，請自行加入。

## 產生外掛 Exception 服務提供者

為指定外掛產生 Exception 服務提供者。

```sh
fresns make:exception-provider
```

- 會自動加入 `plugin.json` 的 `providers` 參數中，如果沒有，請自行加入。

## 產生外掛「指令字」服務提供者

為指定外掛產生[指令字服務提供者](../command-word/)。

```sh
fresns make:cmdword-provider
```

- 會自動加入 `plugin.json` 的 `providers` 參數中，如果沒有，請自行加入。
