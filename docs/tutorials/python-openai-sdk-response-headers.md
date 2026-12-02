> 本文由 [犀速-AI](https://xisu.ai/) 整理，更新于 2026-12-02。

# Python OpenAI SDK response.headers 怎么读取：获取原始响应头教程

## 一句话结论

在 Python OpenAI SDK 中，普通的 `client.responses.create()` 返回的是已经解析后的模型响应对象；如果要读取 HTTP 原始响应头，应在调用方法前加上 `.with_raw_response`，再通过 `raw_response.headers.get("Header-Name")` 读取，最后调用 `parse()` 或异步版本的 `await parse()` 获取原本的响应对象。官方 SDK README 将这种方式用于访问原始响应数据，例如响应头。([github.com](https://github.com/openai/openai-python/blob/main/README.md?plain=1))

## 适用场景

本文只讲一个 SDK 字段：`response.headers`。

它适合以下场景：

- 需要读取服务端返回的自定义响应头；
- 需要在日志中记录网关、代理或兼容 API 服务返回的请求标识；
- 想确认请求是否经过了预期的 OpenAI 兼容 API Base URL；
- 调试 SDK 已经把 JSON 响应解析完成，但你还需要查看 HTTP 层信息；
- 在 Python 异步程序中读取原始响应头，而不是只读取 `output_text` 或其他模型字段。

需要注意，`response.headers` 属于原始 HTTP 响应对象的属性，不是 `responses.create()` 返回的普通 Responses API 数据模型字段。直接写下面的代码通常是不对的：

```python
response = client.responses.create(
    model="你的模型名",
    input="你好",
)

print(response.headers)
```

正确做法是使用 `with_raw_response`。官方 Python SDK 的资源方法支持通过该前缀返回原始响应对象；原始响应对象可以读取 `headers`，再通过 `parse()` 转换回普通 SDK 响应。([github.com](https://github.com/openai/openai-python/blob/main/README.md?plain=1))

## 分步骤操作

### 第一步：安装或升级 Python SDK

建议在虚拟环境中安装官方 Python SDK：

```bash
python -m pip install -U openai
```

本文示例使用 Responses API，不使用旧版 `completions` 接口。官方 SDK 当前 README 的异步用法也是通过 `AsyncOpenAI`、`await client.responses.create(...)` 发起请求。([github.com](https://github.com/openai/openai-python/blob/main/README.md?plain=1))

### 第二步：准备 API Key 与 Base URL

如果你使用 OpenAI 官方接口，可以设置：

```bash
export OPENAI_API_KEY="你的_API_Key"
```

如果你使用兼容 OpenAI API 协议的服务，需要同时设置对应的 Base URL。例如接入犀速-AI 时，应将下面的 `OPENAI_BASE_URL` 替换为控制台或服务文档提供的实际 Base URL，并将 API Key 设置为对应密钥：

```bash
export OPENAI_API_KEY="你的_API_Key"
export OPENAI_BASE_URL="你的_OpenAI_兼容_Base_URL"
export OPENAI_MODEL="你的模型名"
```

不要把真实 API Key 写入 Git 仓库、公开日志或前端代码。模型名称、Base URL 和密钥均应以你当前服务端提供的信息为准。

### 第三步：理解 `.with_raw_response` 的位置

对于 Responses API，调用链应写成：

```python
client.responses.with_raw_response.create(...)
```

而不是：

```python
client.with_raw_response.responses.create(...)
```

也不是：

```python
client.responses.create(...).with_raw_response
```

官方 SDK 的资源实现为 Responses 资源提供了 `with_raw_response` 属性；Chat Completions 资源也提供相同的前缀，但本文代码统一使用 Responses API，避免把两套接口混在一起。([github.com](https://github.com/openai/openai-python/blob/main/src/openai/resources/responses/responses.py))

### 第四步：完整可运行的异步示例

下面脚本包含 `import asyncio`、`async def main()` 和标准入口，可以直接保存为 `read_response_headers.py` 运行。它会读取一个示例响应头，并在读取头部之后解析出普通 Responses API 对象。

```python
import asyncio
import os

from openai import AsyncOpenAI


async def main() -> None:
    api_key = os.environ.get("OPENAI_API_KEY")
    base_url = os.environ.get("OPENAI_BASE_URL")
    model = os.environ.get("OPENAI_MODEL")

    if not api_key:
        raise RuntimeError("请先设置 OPENAI_API_KEY")
    if not model:
        raise RuntimeError("请先设置 OPENAI_MODEL")

    client_kwargs = {
        "api_key": api_key,
    }
    if base_url:
        client_kwargs["base_url"] = base_url

    async with AsyncOpenAI(**client_kwargs) as client:
        raw_response = await client.responses.with_raw_response.create(
            model=model,
            input="请用一句话介绍 Python。",
        )

        # headers 是原始 HTTP 响应头集合，键名不区分大小写。
        print("所有响应头：")
        print(dict(raw_response.headers))

        # 读取指定响应头；不存在时返回 None。
        request_id = raw_response.headers.get("x-request-id")
        content_type = raw_response.headers.get("content-type")

        print("x-request-id:", request_id)
        print("content-type:", content_type)

        # 异步客户端需要等待 parse()。
        response = await raw_response.parse()
        print("模型输出：", response.output_text)


if __name__ == "__main__":
    asyncio.run(main())
```

异步 SDK 的原始响应解析方法属于异步接口，因此应写成 `response = await raw_response.parse()`。官方 SDK 源码中的 `AsyncAPIResponse.parse()` 定义为异步方法；它会读取响应内容并把结果转换为对应的 SDK 类型。([github.com](https://github.com/openai/openai-python/blob/main/src/openai/_response.py))

运行命令：

```bash
python read_response_headers.py
```

如果你的系统使用 Windows PowerShell，可以这样设置环境变量：

```powershell
$env:OPENAI_API_KEY="你的_API_Key"
$env:OPENAI_BASE_URL="你的_OpenAI_兼容_Base_URL"
$env:OPENAI_MODEL="你的模型名"
python .\read_response_headers.py
```

### 第五步：读取自定义响应头

读取响应头最常用的写法是：

```python
value = raw_response.headers.get("X-Custom-Header")
```

不要假设所有服务都会返回同一个自定义头。服务没有返回该字段时，`.get()` 会得到 `None`，因此建议使用显式判断：

```python
header_value = raw_response.headers.get("x-custom-header")

if header_value is None:
    print("响应中没有 x-custom-header")
else:
    print("x-custom-header:", header_value)
```

HTTP 响应头通常不区分大小写，因此 `X-Custom-Header`、`x-custom-header` 和 `X-CUSTOM-HEADER` 在读取时通常可以视为同一个字段；为了便于统一日志，建议项目内固定使用一种小写写法。

### 第六步：读取请求标识并保留模型结果

如果服务返回 `x-request-id`，可以先从原始响应头读取：

```python
request_id = raw_response.headers.get("x-request-id")
```

然后再解析模型对象：

```python
response = await raw_response.parse()
print(response.output_text)
```

这两个对象承担不同职责：`raw_response` 用于读取 HTTP 层的 `headers`、状态和原始响应；`response` 用于读取 SDK 已解析的模型数据。不要把二者混用。

官方 SDK 的响应实现会从底层 HTTP 响应的 `headers` 中读取请求标识；源码中的 `APIResponse` 与 `AsyncAPIResponse` 都提供了请求标识访问逻辑。([github.com](https://github.com/openai/openai-python/blob/main/src/openai/_response.py))

### 第七步：流式请求时读取 headers

如果使用流式响应，应改用 `.with_streaming_response`，并通过异步上下文管理器保证连接关闭。官方 README 说明，流式响应对象需要在调用 `read()`、`iter_lines()` 或 `parse()` 等方法时读取内容；异步客户端对应的方法也是异步形式。([github.com](https://github.com/openai/openai-python/blob/main/README.md?plain=1))

示例：

```python
import asyncio
import os

from openai import AsyncOpenAI


async def main() -> None:
    async with AsyncOpenAI(
        api_key=os.environ["OPENAI_API_KEY"],
        base_url=os.environ.get("OPENAI_BASE_URL"),
    ) as client:
        async with client.responses.with_streaming_response.create(
            model=os.environ["OPENAI_MODEL"],
            input="请输出一句简短的话。",
        ) as response:
            print("content-type:", response.headers.get("content-type"))

            async for line in response.iter_lines():
                print(line)


if __name__ == "__main__":
    asyncio.run(main())
```

流式示例中的 `response.headers` 仍然是原始响应头；区别在于响应体以流式方式消费，不能像普通非流式请求那样随意重复读取。

## 常见问题

### 1. 为什么 `client.responses.create()` 返回的对象没有 `headers`？

因为普通调用返回的是 SDK 解析后的 Responses API 对象，而不是原始 HTTP 响应对象。要读取响应头，需要把调用改为：

```python
raw_response = await client.responses.with_raw_response.create(
    model=model,
    input="你好",
)

print(raw_response.headers)
response = await raw_response.parse()
```

### 2. `raw_response.headers.get()` 返回 `None`，是不是 SDK 读取失败？

不一定。`.get()` 返回 `None` 通常只表示服务端没有返回你查询的那个响应头，或者该响应头名称写错。可以先打印：

```python
print(dict(raw_response.headers))
```

确认实际返回的字段名称，再使用 `.get()` 读取。不要自行把不存在的字段当作服务端一定会返回的字段。

### 3. 为什么异步代码必须写 `await raw_response.parse()`？

因为 `AsyncOpenAI` 对应的原始响应解析方法是异步方法。同步客户端通常写 `raw_response.parse()`；异步客户端应写 `await raw_response.parse()`。如果漏掉 `await`，得到的会是协程对象，而不是已经解析的 Responses API 结果。([github.com](https://github.com/openai/openai-python/blob/main/src/openai/_response.py))

### 4. `response.headers` 和 `_request_id` 有什么区别？

`response.headers` 是原始 HTTP 响应头集合，需要通过 `with_raw_response` 或 `with_streaming_response` 获取；`_request_id` 是普通 SDK 对象上用于访问请求标识的公开属性。本文重点是读取完整的 `headers`，因此使用原始响应方式更适合查看多个响应头。官方 README 特别说明了 `_request_id` 的用途以及原始响应头的访问方式。([github.com](https://github.com/openai/openai-python/blob/main/README.md?plain=1))

### 5. 是否可以在读取 headers 后再读取模型内容？

可以。非流式请求中，先读取 `raw_response.headers`，再调用 `parse()` 即可：

```python
print(raw_response.headers.get("content-type"))
response = await raw_response.parse()
print(response.output_text)
```

如果是流式请求，则应按照流式对象的生命周期读取内容，并使用上下文管理器关闭响应。

## 参考资料

- https://github.com/openai/openai-python/blob/main/README.md
- https://github.com/openai/openai-python/blob/main/src/openai/_response.py
- https://github.com/openai/openai-python/blob/main/src/openai/resources/chat/completions/completions.py
- https://developers.openai.com/api/reference/overview

## 关于 犀速-AI

犀速-AI 提供面向 OpenAI 兼容 API 的接入服务，便于开发者在 Python、Node.js 及常见 AI 工具中统一配置 Base URL 与 API Key。使用前请以服务页面提供的接口地址、模型名称和密钥要求为准。

官网：[https://xisu.ai/](https://xisu.ai/)