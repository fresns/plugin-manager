# 开发指令

## 生成插件 Command

为指定插件生成控制台命令。

```sh
fresns make:command CreateDemoCommand
```

## 生成插件 Migration

为指定插件生成数据库迁移文件。

```sh
fresns make:migration create_demos_table
```

## 生成插件 Seed

为指定插件生成数据填充类。

```sh
fresns make:seeder DemoSeeder
```

## 生成插件 Factory

为指定插件生成模型工厂。

```sh
fresns make:factory FactoryName
```

## 生成插件 Provider

为指定插件生成服务提供者。

```sh
fresns make:provider DemoServiceProvider
```

## 生成插件 Controller

为指定插件生成控制器。

```sh
fresns make:controller PostsController
```

## 生成插件 Model

为指定插件生成模型。

```sh
fresns make:model Post
```

可选参数：

- `--migration`、`-m`：同时创建该模型的数据库迁移文件

## 生成插件 Middleware

为指定插件生成中间件。

```sh
fresns make:middleware CanReadPostsMiddleware
```

## 生成插件 DTO

为指定插件生成 [DTO（数据传输对象）](../dto/)。

```sh
fresns make:dto VerifySignDTO
```

## 生成插件 Mail

为指定插件生成邮件类。

```sh
fresns make:mail SendWeeklyPostsEmail
```

## 生成插件 Notification

为指定插件生成通知类。

```sh
fresns make:notification NotificationAdminOfNewComment
```

## 生成插件 Listener

为指定插件生成事件监听器。可以指定要监听的事件类，也可以使用 `--queued` 选项生成队列化的监听器。

```sh
fresns make:listener NotificationUsersOfANewPost

fresns make:listener NotificationUsersOfANewPost --event=PostWasCreated

fresns make:listener NotificationUsersOfANewPost --event=PostWasCreated --queued
```

## 生成插件 Request

为指定插件生成表单请求类。

```sh
fresns make:request CreatePostRequest
```

## 生成插件 Event

为指定插件生成事件类。

```sh
fresns make:event BlogPostWasUpdated
```

## 生成插件 Job

为指定插件生成任务类。

```sh
fresns make:job JobName

# 同步任务类
fresns make:job JobName --sync
```

## 生成插件 Policy

为指定插件生成授权策略类。

创建新插件时默认不生成 `Policies` 目录，可在 `plugins.php` 中修改 `paths.generator.policies` 的值。

```sh
fresns make:policy PolicyName
```

## 生成插件 Rule

为指定插件生成验证规则类。

创建新插件时默认不生成 `Rules` 目录，可在 `plugins.php` 中修改 `paths.generator.rules` 的值。

```sh
fresns make:rule ValidationRule
```

## 生成插件 Resource

为指定插件生成 API 资源类，可以使用 `--collection` 选项生成资源集合。

创建新插件时默认不生成 `Resources` 目录，可在 `plugins.php` 中修改 `paths.generator.resource` 的值。

```sh
fresns make:resource PostResource

fresns make:resource PostResource --collection
```

## 生成插件 Test

为指定插件生成测试类。

```sh
fresns make:test EloquentPostRepositoryTest
```

## 生成插件任务调度提供者

为指定插件生成任务调度提供者。

```sh
fresns make:schedule-provider
```

- 会自动添加到 `plugin.json` 的 `providers` 参数中，如果没有，请自行添加。

## 生成插件事件服务提供者

为指定插件生成事件服务提供者。

```sh
fresns make:event-provider
```

- 会自动添加到 `plugin.json` 的 `providers` 参数中，如果没有，请自行添加。

## 生成插件 SQL 服务提供者

为指定插件生成 SQL 服务提供者。

```sh
fresns make:sql-provider
```

- 会自动添加到 `plugin.json` 的 `providers` 参数中，如果没有，请自行添加。

## 生成插件 Exception 服务提供者

为指定插件生成 Exception 服务提供者。

```sh
fresns make:exception-provider
```

- 会自动添加到 `plugin.json` 的 `providers` 参数中，如果没有，请自行添加。

## 生成插件「命令字」服务提供者

为指定插件生成[命令字服务提供者](../command-word/)。

```sh
fresns make:cmdword-provider
```

- 会自动添加到 `plugin.json` 的 `providers` 参数中，如果没有，请自行添加。
