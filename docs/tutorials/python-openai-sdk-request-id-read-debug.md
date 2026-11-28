> 本文由 [犀速-AI](https://xisu.ai/) 整理，更新于 2026-11-28。

# Python OpenAI SDK `_request_id` 怎么读取：请求 ID 日志与排错教程

一句话结论：Python OpenAI SDK 会把服务端返回的 `x-request-id` 映射为成功响应对象的 `_request_id`，而失败请求需要从 `APIStatusError.request_id` 读取，记录这个值能够帮助定位单次 API 请求。

## 适用场景

本文只讲一个 SDK 字段：`_request_id`。它适合以下场景：

- 需要确认某一次请求是否已经到达 OpenAI 兼容 API 服务端；
- 调试模型调用失败、响应内容异常或网关转发问题；
- 向服务商提交工单时，提供一条具体请求的关联 ID；
- 在应用日志中关联用户操作、模型请求和服务端返回结果。

`_request_id` 不是模型生成内容，也不是 API Key，更不是客户端自行生成的随机编号。官方 Python SDK 文档说明，成功响应对象中的 `_request_id` 来自响应头 `x-request-id`；这个属性虽然以下划线开头，但被 SDK 明确作为公开属性使用。([github.com](https://github.com/openai/openai-python/blob/main/README.md))

## 一、先确认读取位置

使用 Chat Completions 时，读取位置是顶层响应对象：

```python
completion = await client.chat.completions.create(
    model="你的模型名",
    messages=[{"role": "user", "content": "你好"}],
)

print(completion._request_id)
```

不要从嵌套对象中读取。例如，`completion.usage._request_id` 并不是正确写法。官方模型实现明确说明，`_request_id` 只会附加到顶层响应对象，嵌套对象不会定义这个属性。([github.com](https://github.com/openai/openai-python/blob/main/src/openai/_models.py))

如果服务端没有返回 `x-request-id`，读取结果可能是 `None`。因此，业务代码不要把它强制当作一定存在的字符串，也不要因为它为空就判定 API 请求必然失败。

## 二、安装并准备环境变量

建议使用当前项目已经采用的 OpenAI Python SDK 版本，并通过环境变量保存密钥：

```bash
python -m pip install -U openai
```

设置环境变量时，不要把真实密钥直接写进代码仓库：

```bash
export OPENAI_API_KEY="你的 API Key"
export OPENAI_BASE_URL="https://xn--6qq44cezab0ykiov1v.example.com/v1%22
export OPENAI_MODEL="你的模型名"
```

Windows PowerShell 可以写成：

```powershell
$env:OPENAI_API_KEY="你的 API Key"
$env:OPENAI_BASE_URL="https://xn--6qq44cezab0ykiov1v.example.com/v1%22
$env:OPENAI_MODEL="你的模型名"
```

如果使用犀速-AI，将示例中的 `OPENAI_BASE_URL` 和 `OPENAI_API_KEY` 替换为控制台提供的 OpenAI 兼容接口地址与密钥即可；具体模型名称以当前控制台可用模型为准。

## 三、完整可运行的异步示例

下面的脚本使用 `AsyncOpenAI` 和 `chat.completions.create`，没有使用旧版 `completions` 接口。脚本会分别演示成功响应的 `_request_id`，以及 HTTP 状态错误中的 `request_id`。

保存为 `request_id_demo.py`：

```python
import asyncio
import os

import openai
from openai import AsyncOpenAI


async def main() -> None:
    api_key = os.environ.get("OPENAI_API_KEY")
    base_url = os.environ.get("OPENAI_BASE_URL")
    model = os.environ.get("OPENAI_MODEL")

    if not api_key:
        raise RuntimeError("请先设置 OPENAI_API_KEY")
    if not base_url:
        raise RuntimeError("请先设置 OPENAI_BASE_URL")
    if not model:
        raise RuntimeError("请先设置 OPENAI_MODEL")

    client = AsyncOpenAI(
        api_key=api_key,
        base_url=base_url,
    )

    try:
        completion = await client.chat.completions.create(
            model=model,
            messages=[
                {"role": "user", "content": "请用一句话回答：什么是 API 请求 ID？"}
            ],
        )

        print("request_id:", completion._request_id)
        print("content:", completion.choices[0].message.content)

    except openai.APIStatusError as exc:
        print("status_code:", exc.status_code)
        print("request_id:", exc.request_id)
        print("body:", exc.body)
        raise


if __name__ == "__main__":
    asyncio.run(main())
```

运行：

```bash
python request_id_demo.py
```

成功时，输出可能类似下面的结构；实际 ID 由服务端生成，不能自行预测：

```text
request_id: req_xxxxxxxxx
content: API 请求 ID 是服务端为单次请求分配的标识。
```

这里的关键点有两个：第一，`completion._request_id` 属于成功返回的顶层响应对象；第二，异常分支不能访问不存在的 `completion`，而应捕获 `openai.APIStatusError` 后读取 `exc.request_id`。

## 四、失败请求为什么要读取 `exc.request_id`

当 API 返回 4xx 或 5xx 状态码时，Python SDK 会抛出 `APIStatusError` 或其具体子类，而不是返回一个可以继续读取的正常响应对象。SDK 的异常定义包含 `status_code`、`response` 和 `request_id`，其中 `request_id` 同样来自响应头 `x-request-id`。([github.com](https://github.com/openai/openai-python/blob/main/src/openai/_exceptions.py))

因此，下面这种写法不适合排查失败请求：

```python
completion = await client.chat.completions.create(...)
print(completion._request_id)
```

只要请求在调用处抛出异常，赋值语句就不会完成，后面的 `completion` 也不会存在。正确方式是：

```python
try:
    completion = await client.chat.completions.create(
        model=model,
        messages=[{"role": "user", "content": "你好"}],
    )
    print(completion._request_id)
except openai.APIStatusError as exc:
    print(exc.request_id)
```

如果 `exc.request_id` 为 `None`，只能说明当前异常对象没有取得 `x-request-id`，不能单凭这一点判断请求是否完全没有离开客户端。还应结合 `status_code`、`exc.body`、Base URL、网络日志和服务端记录继续判断。

## 五、如何把 `_request_id` 写入应用日志

实际项目中，不建议只用 `print`。可以把它和业务请求编号、模型名、HTTP 状态码一起记录，但不要记录 API Key 或完整的敏感提示词：

```python
try:
    completion = await client.chat.completions.create(
        model=model,
        messages=[{"role": "user", "content": "你好"}],
    )
    print({
        "event": "llm_success",
        "model": model,
        "request_id": completion._request_id,
    })
except openai.APIStatusError as exc:
    print({
        "event": "llm_error",
        "model": model,
        "status_code": exc.status_code,
        "request_id": exc.request_id,
    })
```

建议保留以下字段：

1. 应用自己的业务请求编号；
2. 调用的模型名称；
3. `_request_id` 或 `exc.request_id`；
4. 失败时的 HTTP 状态码；
5. 请求开始时间、结束时间和耗时。

这样做的目的不是让 `_request_id` 取代业务日志，而是让本地日志与服务端日志能够通过同一个标识进行关联。官方 SDK 的测试也验证了响应头中的 `x-request-id` 会被放入解析后的模型对象 `_request_id`，异步响应同样适用。([github.com](https://github.com/openai/openai-python/blob/main/tests/test_response.py))

## 常见问题

### 1. `completion._request_id` 报 `AttributeError`，怎么办？

先确认 `completion` 是否确实是 OpenAI Python SDK 返回的顶层响应对象，而不是 `completion.choices[0]`、`completion.usage` 或自行转换后的字典。`_request_id` 只附加到顶层响应对象，嵌套对象不提供这个字段。([github.com](https://github.com/openai/openai-python/blob/main/src/openai/_models.py))

如果你已经调用了 `completion.model_dump()` 或 `to_dict()`，得到的通常是普通字典，此时应使用字典访问方式检查内容；不过请求 ID 是否包含在序列化结果中不应作为业务逻辑依赖，最稳妥的方式是在收到 SDK 响应后直接保存 `completion._request_id`。

### 2. 为什么成功响应的字段叫 `_request_id`，异常里却叫 `request_id`？

这是 SDK 当前公开接口的两种对象设计：正常返回的模型对象使用 `_request_id`，HTTP 状态异常对象使用 `request_id`。官方 README 也特别说明，虽然 `_request_id` 带有下划线，但它是文档化的公开属性；其他未文档化的下划线属性不应照此类推。([github.com](https://github.com/openai/openai-python/blob/main/README.md))

### 3. `_request_id` 是 `None`，是不是 API Key 无效？

不是。`None` 只表示 SDK 没有从对应响应中取得 `x-request-id`。它不能单独证明 API Key、Base URL、模型名称或网络状态有问题。请同时检查异常类型、`status_code`、`exc.body`、请求地址和服务商日志；如果是成功响应，则检查服务端是否返回了该响应头。

### 4. 流式请求也能直接读取 `_request_id` 吗？

流式响应的读取时机与普通非流式对象不同，不能简单假设在创建流对象后就拿到完整的顶层模型。本文示例针对非流式 `chat.completions.create`，便于先验证请求 ID 的基本读取路径。若项目使用流式输出，应根据当前 SDK 版本的流对象和服务端响应头处理方式单独验证，不要把普通响应对象的写法直接套用到每个流式事件上。

### 5. 可以把请求 ID 返回给前端吗？

可以根据产品需求决定，但通常更适合返回一个经过筛选的诊断字段，而不是暴露完整内部错误对象。无论是否返回，都不要把 API Key、完整请求头、代理信息或未经处理的敏感错误体直接发送给终端用户。

## 参考资料

以下资料均为本次检索并实际打开的官方 OpenAI Python SDK 仓库页面：

1. https://github.com/openai/openai-python/blob/main/README.md
2. https://github.com/openai/openai-python/blob/main/src/openai/_exceptions.py
3. https://github.com/openai/openai-python/blob/main/src/openai/_models.py
4. https://github.com/openai/openai-python/blob/main/src/openai/_response.py
5. https://github.com/openai/openai-python/blob/main/tests/test_response.py

## 关于 犀速-AI

犀速-AI 提供面向开发者的 OpenAI 兼容 API 接入服务与使用文档，覆盖 Base URL、API Key、SDK 和常见 AI 工具配置。模型可用性、接口地址与具体配置请以官方控制台和文档中的当前信息为准。

官网：https://xisu.ai/