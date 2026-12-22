# 命令字使用

插件与主程序之间，插件与插件之间，均通过[命令字](https://github.com/fresns/cmd-word-manager)通讯，一个完整的通讯流程包括请求输入 `input` 和结果输出 `output`。

## 请求输入 input

| 名称 | 说明 |
| --- | --- |
| `\FresnsCmdWord` | 命令字立面（Facades） |
| `FresnsEmail` | 请求对象 `fskey`，不传（`plugin()`）或填 `Fresns` 则表示由主程序处理请求 |
| `sendEmail` | 命令字（可参考 [Fresns 命令字](https://docs.fresns.org/zh-hans/extensions/supports/cmd-words/basic.html)） |
| `$wordBody` | 命令字传参的参数列表 |

```php
// $参数数组名 = [参数数组];
$wordBody = [
    'email' => '收件地址',
    'title' => '邮件标题',
    'content' => '邮件内容',
];

// \命令字立面::plugin('插件名')->命令字($参数数组名)
\FresnsCmdWord::plugin('FresnsEmail')->sendEmail($wordBody);
```

**另一种写法**

```php
\FresnsCmdWord::plugin('FresnsEmail')->sendEmail([
    'email' => '收件地址',
    'title' => '邮件标题',
    'content' => '邮件内容',
]);
```

## 结果输出 output

| 参数 | 说明 |
| --- | --- |
| code | 状态码 |
| message | 状态信息 |
| data | 输出数据 |

```json
// 成功
{
    "code": 0,
    "message": "ok",
    "data": {
        //命令字输出数据
    }
}

// 失败
{
    "code": 21001,
    "message": "插件不存在",
    "data": {
        //命令字输出数据
    }
}
```

## 错误码 error code

| Code | Message |
| --- | --- |
| 21000 | 未配置插件 |
| 21001 | 插件不存在 |
| 21002 | 命令字不存在 |
| 21003 | 命令字未知错误 |
| 21004 | 命令字无响应 |
| 21005 | 命令字请求参数错误 |
| 21006 | 命令字执行请求出错 |
| 21007 | 命令字响应结果不正确 |
| 21008 | 数据异常，查询不到或者数据重复 |
| 21009 | 执行异常，文件丢失或者记录错误 |
| 21010 | 命令字功能已关闭 |
| 21011 | 命令字配置不正确 |

其中，以下错误码由命令字管理器自动返回，其余错误码供插件开发者使用。

| Code | 返回时机 |
| --- | --- |
| 21001 | 插件未安装或未启用 |
| 21002 | 插件没有注册该命令字 |
| 21004 | 命令字没有返回任何内容（`null`） |
| 21005 | 参数未通过 [DTO](../dto/) 验证，`data` 中为具体原因 |
| 21006 | 处理命令字的类或方法不存在 |
| 21007 | 命令字的返回结果不符合[输出](development.md#输出)要求，`data` 中为具体原因 |

## 结果处理 fresnsResp

如果你是标准的使用命令字返参结果，可以借助 Fresns Response 帮助你快速处理请求的返参。

**示例：**
```php
$fresnsResp = \FresnsCmdWord::plugin('FresnsEmail')->sendEmail($wordBody);
```

**处理异常情况**
```php
if ($fresnsResp->isErrorResponse()) {
    return $fresnsResp->getErrorResponse();
}
```

**处理正常情况**
```php
$fresnsResp->getOrigin(); //获取原始数据(code+message+data)

$fresnsResp->getCode(); //只获取 code
$fresnsResp->getMessage(); //只获取 message
$fresnsResp->getData(); //只获取 data 全量数据
$fresnsResp->getData('user.nickname'); //只获取 data 中指定参数，比如 data.user.nickname
$fresnsResp->getData('user.nickname', '默认值'); //指定参数不存在时的默认值

$fresnsResp->isSuccessResponse(); //请求是否成功，即 code 为 0
$fresnsResp->isErrorResponse(); //请求是否失败，即 code 不为 0

$fresnsResp->getErrorResponse(); //内部使用输出原始数据，API 调用输出 JSON
```

::: tip 提示
期望返回 JSON 的请求（`Accept: application/json`），`getErrorResponse()` 会抛出异常中断执行，并输出 `code` 和 `message`；其他情况则以数组形式返回原始数据。
:::
