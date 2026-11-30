# Python OpenAI SDK usage 怎么读取：Chat Completions Token 用量统计

> 本文由 [犀速-AI](https://xisu.ai/) 整理，更新于 2026-11-30。

**一句话结论：**使用 Python OpenAI SDK 的 Chat Completions 接口完成一次非流式请求后，直接读取 `response.usage`，即可获得本次请求的输入 Token、输出 Token 和总 Token 数量。

## 适用场景

本文只讲一个 SDK 字段：`usage`。它适合以下场景：

- 在 Python 程序中记录每次请求的 Token 用量；
- 区分输入内容和模型输出分别消耗了多少 Token；
- 对话应用中累计单次会话或单个用户的 Token 使用量；
- 排查“为什么一次请求消耗较多”的问题；
- 在接入 OpenAI 兼容 API 时，为后续用量统计和预算控制保留数据。

本文使用的是 `client.chat.completions.create(...)`，不是旧版 `client.completions.create(...)`，也不展开讨论 Responses API。OpenAI Python SDK 的 API 清单将 Chat Completions 的创建方法标记为返回 `ChatCompletion`，而 `CompletionUsage` 类型包含 `completion_tokens`、`prompt_tokens` 和 `total_tokens` 三个核心字段。([github.com](https://github.com/openai/openai-python/blob/main/api.md))

## 1. 安装 Python SDK

建议在虚拟环境中安装或升级官方 Python SDK：

```bash
python -m pip install -U openai
```

官方 Python SDK 的异步用法是导入 `AsyncOpenAI`，并对 API 调用使用 `await`；同步客户端和异步客户端的调用结构保持一致。([github.com](https://github.com/openai/openai-python))

## 2. 准备 API Key、Base URL 和模型名

先准备三个环境变量：

```bash
export OPENAI_API_KEY="你的_API_Key"
export OPENAI_BASE_URL="你的_OpenAI_兼容接口_Base_URL"
export OPENAI_MODEL="控制台中可用的模型名"
```

Windows PowerShell 可以这样设置：

```powershell
$env:OPENAI_API_KEY = "你的_API_Key"
$env:OPENAI_BASE_URL = "你的_OpenAI_兼容接口_Base_URL"
$env:OPENAI_MODEL = "控制台中可用的模型名"
```

如果你使用犀速-AI，请以服务控制台或接入文档中提供的 Base URL、API Key 和模型标识为准，不要把示例中的占位符直接用于生产请求。模型名称必须与当前账号实际可用的模型保持一致。

为了避免 API Key 出现在源代码、Git 提交记录或截图中，建议使用环境变量读取密钥。下面的完整脚本同样从环境变量读取配置。

## 3. 完整可运行的异步最小请求

将下面内容保存为 `read_usage.py`：

```python
import asyncio
import os

from openai import AsyncOpenAI


async def main() -> None:
    api_key = os.environ["OPENAI_API_KEY"]
    base_url = os.environ["OPENAI_BASE_URL"]
    model = os.environ["OPENAI_MODEL"]

    client = AsyncOpenAI(
        api_key=api_key,
        base_url=base_url,
    )

    response = await client.chat.completions.create(
        model=model,
        messages=[
            {
                "role": "user",
                "content": "请用一句话说明什么是 Token。",
            }
        ],
    )

    print("模型输出：")
    print(response.choices[0].message.content)

    usage = response.usage
    if usage is None:
        print("本次响应没有返回 usage 字段。")
        return

    print("\\nToken 用量：")
    print(f"输入 Token：{usage.prompt_tokens}")
    print(f"输出 Token：{usage.completion_tokens}")
    print(f"总 Token：{usage.total_tokens}")


if __name__ == "__main__":
    asyncio.run(main())
```

运行：

```bash
python read_usage.py
```

这段脚本使用的是 Chat Completions 接口，调用结束后从返回对象读取 `response.usage`。官方 Cookbook 也使用 `response.usage.prompt_tokens` 读取请求消耗的输入 Token；SDK 类型定义则明确了三个核心计数的含义：`prompt_tokens` 是提示内容 Token 数，`completion_tokens` 是生成内容 Token 数，`total_tokens` 是两者之和。([github.com](https://github.com/openai/openai-cookbook/blob/main/examples/data/oai_docs/text-generation.txt))

## 4. 如何理解三个核心数值

### `usage.prompt_tokens`

表示本次请求输入部分消耗的 Token 数。输入通常包括消息中的角色信息、用户问题、系统提示词以及多轮对话中一并发送的历史消息。对话历史越长，这个数值通常越大。

### `usage.completion_tokens`

表示模型本次生成的输出内容消耗的 Token 数。回答越长，通常消耗的输出 Token 越多。它与中文字符数不是简单的一对一关系，因此不要直接用字符串长度代替 Token 用量。

### `usage.total_tokens`

表示本次请求的总 Token 数，通常可以理解为输入 Token 与输出 Token 的合计。进行日志记录时，优先保存这个字段；需要分析输入和输出比例时，再同时保存前两个字段。

可以把它们整理成一条结构化日志：

```python
usage_log = {
    "prompt_tokens": usage.prompt_tokens,
    "completion_tokens": usage.completion_tokens,
    "total_tokens": usage.total_tokens,
}
print(usage_log)
```

如果要写入 JSON 日志、数据库或监控系统，建议保持字段名不变，便于后续查询和汇总。

## 5. 在多轮对话中记录 usage

多轮对话请求一般会把历史消息再次放进 `messages`。因此，每一次请求都应该单独读取一次 `response.usage`，不要只在程序启动时读取一次。

```python
history = [
    {"role": "user", "content": "我想学习 Python。"},
    {"role": "assistant", "content": "可以先从变量、条件语句和函数开始。"},
    {"role": "user", "content": "下一步应该学什么？"},
]

response = await client.chat.completions.create(
    model=model,
    messages=history,
)

if response.usage is not None:
    print(response.usage.total_tokens)
```

这段片段需要放在已经创建好的异步函数和客户端中使用。随着历史消息增加，输入部分的 Token 可能持续上升；因此，实际应用可以按会话累计 `total_tokens`，并在达到内部预算后压缩历史、限制上下文长度或提示用户开启新会话。

## 常见问题

### 1. `response.usage` 为什么是 `None`？

首先确认请求是否成功返回了完整的非流式响应，并检查服务端是否返回了 `usage` 字段。本文示例没有设置 `stream=True`，因此适合作为最小验证用例。如果服务端是兼容实现但没有返回用量字段，Python SDK 不会凭空计算服务端实际使用量，此时只能以服务端账单、控制台或接口返回为准。

### 2. `total_tokens` 是否一定等于前两个字段相加？

对于标准 Chat Completions 响应，`total_tokens` 用于表示请求总 Token 数，SDK 类型文档将其说明为提示 Token 与生成 Token 的总数。实际使用时仍应以当前接口返回的数据为准，并保留完整的 `usage` 记录，特别是服务端可能提供额外的详细用量字段时。([github.com](https://github.com/openai/openai-python/blob/main/src/openai/types/completion_usage.py))

### 3. 为什么输入内容不长，`prompt_tokens` 仍然比较大？

Token 统计不只计算你眼前输入框中的文字。系统提示词、历史消息、消息角色和接口格式等内容也可能计入输入部分。官方 Cookbook 提醒，每条消息的角色、内容及其他字段都会影响输入 Token 数，并且具体计算可能随实现变化。([github.com](https://github.com/openai/openai-cookbook/blob/main/examples/data/oai_docs/text-generation.txt))

### 4. 流式输出也能直接读取同样的 `usage` 吗？

不要把本文的非流式示例直接套到流式请求上。流式响应会分成多个事件返回，完整输出和用量的处理方式取决于接口及兼容服务的实现。首次排查 `usage` 时，建议先使用本文的非流式请求确认 Base URL、API Key、模型名和字段读取逻辑，再根据目标服务的流式文档单独处理。

### 5. `usage` 可以直接换算成费用吗？

不能只凭 `total_tokens` 和一个固定单价得出通用费用。费用还可能与模型、输入输出分别计费、缓存策略、服务商计费规则以及账号配置有关。建议把 `prompt_tokens`、`completion_tokens` 和 `total_tokens` 保存下来，再按照实际服务商公布的计费规则核对；不要把本文中的 Token 数当作价格承诺。

## 参考资料

- https://github.com/openai/openai-python
- https://github.com/openai/openai-python/blob/main/src/openai/types/completion_usage.py
- https://github.com/openai/openai-cookbook/blob/main/examples/data/oai_docs/text-generation.txt
- https://github.com/openai/openai-python/blob/main/api.md

## 关于 犀速-AI

犀速-AI 提供 OpenAI 兼容 API 接入能力，方便开发者在 Python、Node.js 及常见 AI 工具中复用熟悉的 SDK 调用方式。具体可用模型、Base URL 和账户配置请以官方页面为准。

官网：https://xisu.ai/