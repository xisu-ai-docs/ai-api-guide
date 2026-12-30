> 本文由 [犀速-AI](https://xisu.ai/) 整理，更新于 2026-12-30。

# Python OpenAI SDK NotFoundError 怎么处理：404 错误字段读取与排查

## 一句话结论

Python OpenAI SDK 收到 HTTP 404 时通常会抛出 `openai.NotFoundError`；先读取 `status_code`、`body`、`code`、`param`、`type` 和 `request_id`，再按“模型名称 → Base URL → API 路径 → 服务端权限”顺序排查，不要只根据异常字符串猜原因。

## 适用场景

本文只处理一个问题：**Python OpenAI SDK 如何识别和排查 `NotFoundError`**。它适合以下情况：

- 调用 OpenAI 兼容 API 时返回 `404 Not Found`；
- 代码中捕获到了 `openai.APIStatusError`，但不知道如何进一步判断是不是 404；
- 模型名称看起来正确，但服务端仍返回模型不存在、路径不存在或资源不可用；
- 需要把错误的 `code`、原始 `body` 和请求 ID 写入日志，方便服务商或网关定位。

本文不绑定某个具体的 `openai` 包版本。官方仓库当前文档说明，非成功的 4xx/5xx 响应会抛出 `APIStatusError` 的子类，其中 404 对应 `NotFoundError`；具体字段和行为应以你项目实际安装版本的官方文档为准。([github.com](https://github.com/openai/openai-python/blob/main/README.md))

## 分步骤排查

### 第 1 步：确认异常类型

`NotFoundError` 是 Python SDK 暴露的异常类，可以直接从 `openai` 模块导入，也可以通过 `openai.NotFoundError` 访问。官方源码将它定义为 `APIStatusError` 的子类，并将 `status_code` 固定为 `404`。([github.com](https://github.com/openai/openai-python/blob/main/src/openai/_exceptions.py))

```python
import os
from openai import OpenAI, NotFoundError

client = OpenAI(
    api_key=os.environ["OPENAI_API_KEY"],
    # 使用 OpenAI 兼容服务时，填写该服务官方提供的 Base URL。
    # base_url=os.environ["OPENAI_BASE_URL"],
)

try:
    response = client.responses.create(
        model="replace-with-your-model-id",
        input="Hello",
    )
    print(response.output_text)
except NotFoundError as exc:
    print("捕获到 404 NotFoundError")
    print("status_code:", exc.status_code)
```

如果你希望同时处理其他 HTTP 错误，可以捕获父类：

```python
import openai

try:
    response = client.responses.create(
        model="replace-with-your-model-id",
        input="Hello",
    )
except openai.NotFoundError as exc:
    print("明确的 404 错误:", exc)
except openai.APIStatusError as exc:
    print("其他 4xx/5xx 错误:", exc.status_code)
```

### 第 2 步：打印 SDK 已解析的错误字段

官方异常实现会保存服务端返回的 `body`。当响应体是 JSON 对象时，SDK 还会尝试读取其中的 `code`、`param` 和 `type` 字段；如果响应体不是对象，这些字段可能是 `None`。因此，排查时应优先打印结构化字段，同时保留完整的 `body`。([github.com](https://github.com/openai/openai-python/blob/main/src/openai/_exceptions.py))

```python
import json
import openai

try:
    response = client.responses.create(
        model="replace-with-your-model-id",
        input="Hello",
    )
except openai.NotFoundError as exc:
    print("status_code:", exc.status_code)
    print("message:", exc.message)
    print("code:", exc.code)
    print("param:", exc.param)
    print("type:", exc.type)
    print("body:", json.dumps(exc.body, ensure_ascii=False, default=str))
    print("request_id:", exc.request_id)
```

这些字段的含义可以这样理解：

| 字段 | 用途 | 可能为空吗 |
| --- | --- | --- |
| `status_code` | HTTP 状态码，`NotFoundError` 通常为 `404` | 通常不为空 |
| `message` | SDK 生成或转发的错误消息 | 通常不为空 |
| `body` | 服务端返回的解析后响应体，或无法解析时的原始内容 | 可以为空 |
| `code` | 服务端 JSON 中的业务错误码 | 可以为空 |
| `param` | 服务端指出有问题的参数名 | 可以为空 |
| `type` | 服务端返回的错误类型 | 可以为空 |
| `request_id` | 从响应头中读取的请求 ID | 可能为空 |
| `response` | SDK 保存的 HTTP 响应对象 | 通常存在于 `APIStatusError` |

不要假设所有兼容 API 都会返回同样的 `code` 或 `type`。如果服务端只返回纯文本，或者返回 JSON 但没有这些键，SDK 只能提供已经收到的内容，不能替服务端补全原因。

### 第 3 步：先核对模型名称

最常见的 404 原因是模型 ID 不存在、拼写错误，或者当前 API Key 没有访问该模型的权限。应当把代码里的 `model` 与服务控制台、项目配置或服务端返回的可用模型列表逐字对照，重点检查：

1. 大小写是否一致；
2. 是否误把展示名称当成 API 模型 ID；
3. 是否混入了多余空格、引号或版本后缀；
4. 是否把另一个平台的模型 ID 直接复制过来；
5. 当前密钥是否属于正确的项目或账户。

如果你使用犀速-AI等 OpenAI 兼容服务，应以该服务控制台实际提供的模型 ID 为准，并将同一个模型 ID 同时用于客户端配置和请求参数。不要因为模型名称在其他平台存在，就推断它一定能在当前 Base URL 下使用。

### 第 4 步：核对 Base URL 是否指向正确服务

模型名称正确但仍返回 404 时，第二个重点是 `base_url`。常见错误包括：

- 把完整接口路径误写进了 `base_url`；
- 重复添加 `/v1`，导致实际请求路径出现两次版本前缀；
- 把网页地址、控制台地址或文档地址当成 API 地址；
- 环境变量没有被当前进程读取，代码仍然请求默认地址；
- 开发环境和生产环境使用了不同的 Base URL。

建议在程序启动时打印经过脱敏处理的 Base URL，例如只打印协议、域名和路径，不打印 API Key：

```python
import os

base_url = os.environ.get("OPENAI_BASE_URL")
print("OPENAI_BASE_URL:", base_url)
```

如果使用显式参数，写法应保持清晰：

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["OPENAI_API_KEY"],
    base_url=os.environ["OPENAI_BASE_URL"],
)
```

不要把密钥打印到日志、提交到代码仓库或粘贴到公开工单中。

### 第 5 步：区分“资源不存在”和“路径不存在”

同样是 404，原因可能完全不同：

- **资源不存在**：请求路径可达，但模型、文件或其他资源不存在；
- **路径不存在**：Base URL 或 API 版本前缀错误，服务端没有匹配到接口；
- **网关重写错误**：反向代理把请求转发到了错误的上游路径；
- **服务端隐藏权限信息**：部分服务会用 404 代替明确的权限错误。

可以结合 `exc.body`、`exc.message` 和 `exc.response.url` 判断请求实际发往哪里：

```python
import openai

try:
    client.responses.create(
        model="replace-with-your-model-id",
        input="Hello",
    )
except openai.NotFoundError as exc:
    print("url:", exc.response.url)
    print("status:", exc.status_code)
    print("request_id:", exc.request_id)
    print("body:", exc.body)
```

`response.url` 只用于核对请求目标，不要把其中可能包含敏感查询参数的完整地址直接发送到公开渠道。对于 OpenAI 兼容服务，最终应由服务商根据 `request_id` 和服务端日志确认请求是否到达正确的路由。

## 常见问题

### 1. `NotFoundError` 和 `APIStatusError` 有什么区别？

`NotFoundError` 专门对应 404，是 `APIStatusError` 的子类。只想处理资源不存在时捕获 `NotFoundError`；如果需要统一处理所有 4xx/5xx，再捕获 `APIStatusError`。捕获父类后仍然可以通过 `exc.status_code` 区分具体状态码。

### 2. 为什么 `exc.code` 是 `None`？

`code` 来自服务端错误响应体中的 `code` 字段，并不是 Python SDK 为每个 404 自动生成的固定值。如果服务端没有返回该字段、返回了非对象内容，或者兼容接口采用了不同的错误格式，`exc.code` 就可能是 `None`。此时应查看 `exc.body` 和 `exc.message`，不要把 `None` 当成 SDK 失效。

### 3. 404 一定表示模型不存在吗？

不一定。404 也可能来自错误的 Base URL、重复的路径前缀、网关路由错误、接口版本不匹配，或服务端对权限信息的隐藏处理。应先查看 `exc.response.url` 和 `exc.body`，再核对模型 ID 与服务端文档。

### 4. 可以直接重试 `NotFoundError` 吗？

通常不建议无条件重试。模型 ID 拼写错误或 API 路径错误不会因为重试而自动恢复。只有在服务商明确说明路由正在切换、配置正在同步等情况下，才应按照服务商建议处理；否则应先修正请求配置。

### 5. 日志中应该记录哪些信息？

建议记录 `status_code`、脱敏后的请求 URL、`code`、`param`、`type`、`body` 摘要和 `request_id`。不要记录完整 API Key，也不要把包含敏感提示词、用户隐私或业务数据的原始请求体直接写入普通应用日志。

## 参考资料

- https://github.com/openai/openai-python/blob/main/README.md
- https://github.com/openai/openai-python/blob/main/src/openai/_exceptions.py
- https://github.com/openai/openai-python/blob/main/src/openai/__init__.py

## 关于 犀速-AI

犀速-AI 提供面向 OpenAI 兼容 API 的接入说明，覆盖 Base URL、API Key、Python/Node.js SDK 以及常见开发工具配置。你可以访问官网 https://xisu.ai/ 了解平台与文档信息。