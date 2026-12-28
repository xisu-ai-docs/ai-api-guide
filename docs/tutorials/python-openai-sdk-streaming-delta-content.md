# Python OpenAI SDK 流式输出怎么读取：delta.content 为空与文本拼接教程

> 本文由 [犀速-AI](https://xisu.ai/) 整理，更新于 2026-12-28。

**一句话结论：** 使用 Python OpenAI SDK 调用 Chat Completions 并开启 `stream=True` 后，应当逐个遍历响应分块，从 `chunk.choices[0].delta.content` 读取新增文本，跳过没有候选项或没有文本的分块，最后按照接收顺序拼接完整回复。

## 适用场景

如果你已经能够使用 Python 调用 OpenAI 兼容接口，但在开启流式输出后遇到以下情况，可以按照本文检查文本读取逻辑：

- 普通请求能够返回完整回答，开启 `stream=True` 后却不知道怎样获取正文。
- 控制台输出的文字中夹杂着 `None`。
- 直接拼接流式响应时出现字符串与 `NoneType` 无法相加的问题。
- 希望像聊天窗口一样边接收边显示内容，同时保存最终回答。
- 流式输出的英文单词之间缺少空格，或者 Markdown 代码块的缩进发生变化。

本文仅讨论 **Chat Completions 流式响应中的 `delta.content` 字段**，以单个候选回答、普通文本输出为例，不涉及其他 API 的事件结构，也不展开工具调用参数解析。

示例依据 OpenAI 官方 Python SDK 仓库中的流式示例、响应类型定义和 API 参考文档编写。本文采用版本无关的字段核查方法，不指定未经确认的 SDK 发布版本；实际项目中的方法签名与返回类型请以目标版本的官方文档为准。

## 第一步：理解 delta.content 返回的是什么

在非流式请求中，通常可以在收到完整响应后直接读取回答：

```python
text = completion.choices[0].message.content
```

开启流式输出后，程序需要逐个消费响应分块，也就是通常所说的 `chunk`。每个分块可能只携带一部分新增内容，因此读取路径变成：

```python
text = chunk.choices[0].delta.content
```

两种读取方式的区别如下：

| 对比项 | 非流式请求 | 流式请求 |
| --- | --- | --- |
| 返回形式 | 完整响应对象 | 可逐个遍历的响应分块 |
| 正文读取路径 | `choices[0].message.content` | `choices[0].delta.content` |
| 文本处理方式 | 直接读取 | 按顺序累积 |
| 是否需要处理无正文的分块 | 不涉及分块 | 需要 |

根据 OpenAI 官方 `ChatCompletionChunk` 类型定义，`ChoiceDelta.content` 是可选字符串，其定义为 `Optional[str]`，默认值是 `None`。

这意味着，收到一个响应分块，并不代表这个分块一定包含可以显示的文字。

例如，下面是一组用于解释读取逻辑的模拟数据，并非真实接口调用记录：

| 分块顺序 | `delta.content` 的值 | 累积正文 |
| --- | --- | --- |
| 1 | `None` | 空字符串 |
| 2 | `"你好"` | 你好 |
| 3 | `"，"` | 你好， |
| 4 | `"世界"` | 你好，世界 |
| 5 | `"！"` | 你好，世界！ |
| 6 | `None` | 你好，世界！ |

实际请求中的分块边界由响应内容决定，不要假设每个分块恰好包含一个汉字、一个单词或者一个完整句子。

## 第二步：确认本地 SDK 与现有调用代码

如果项目已经安装了 Python OpenAI SDK，可以先在运行项目的 Python 环境中执行：

```bash
python -m pip show openai
```

重点查看输出中的 `Version` 和 `Location`，确认当前解释器使用的是哪个安装环境及哪个版本的软件包。

本文不要求为了读取一个字段而升级或降级 SDK。如果现有项目已经能够完成普通 Chat Completions 请求，建议先保留原来的客户端配置和模型名称，只修改流式输出相关代码。

如果使用犀速-AI 提供的兼容接口，请沿用已经验证可用的客户端、Base URL 和模型 ID，并确认所选模型及接口支持 Chat Completions 流式请求。具体支持情况需以服务端实际说明为准。

接下来的示例使用已有的 `client` 对象和 `model_id` 字符串，不需要把 API Key 写入示例代码。

## 第三步：开启流式请求并实时打印文本

对于已经能够正常调用 Chat Completions 的项目，可以将原来的请求和正文读取部分替换为以下函数：

```python
def print_stream(client, model_id):
    stream = client.chat.completions.create(
        model=model_id,
        messages=[
            {
                "role": "user",
                "content": "请用三句话介绍 Python。",
            }
        ],
        stream=True,
    )

    for chunk in stream:
        if not chunk.choices:
            continue

        content = chunk.choices[0].delta.content

        if content is not None:
            print(content, end="", flush=True)

    print()
```

在已经完成客户端初始化、并定义了模型名称的项目中调用：

```python
print_stream(client, model_id)
```

这段代码与普通文本请求相比，主要有四处需要注意。

### 1. 使用 stream=True

该参数用于请求流式返回。此时需要遍历返回的流，而不是把返回值直接当作完整回答对象读取。

### 2. 先判断 chunk.choices 是否为空

```python
if not chunk.choices:
    continue
```

OpenAI 官方流式事件文档说明，在启用额外用量分块等情况下，最后一个分块的 `choices` 可能为空。

如果没有判断就访问 `chunk.choices[0]`，空列表会导致索引越界。由于本文只收集正文，遇到没有候选项的分块时可以直接跳过。

### 3. 判断 content 是否为 None

```python
if content is not None:
    print(content, end="", flush=True)
```

这样可以避免把 Python 的空值打印成字面文字 `None`，同时保留原本属于正文的空格和换行。

### 4. 不要为每个分块额外添加换行

`print()` 默认会在输出结尾添加换行。设置 `end=""` 后，相邻的文本分块可以连续显示。

`flush=True` 表示主动刷新 Python 的输出缓冲区，适合在终端观察逐步生成的文本。它不会改变服务端生成内容的方式，也不能保证其他中间环节不存在缓冲。

## 第四步：实时输出并保存完整回答

实际开发中，只把内容打印到终端通常还不够。例如，聊天应用需要在生成结束后将最终正文保存到数据库，或者返回给其他业务函数。

可以使用列表收集每次收到的文本，遍历结束后通过 `join()` 合并：

```python
def collect_stream(client, model_id, prompt):
    stream = client.chat.completions.create(
        model=model_id,
        messages=[
            {"role": "user", "content": prompt}
        ],
        stream=True,
    )

    parts = []

    for chunk in stream:
        if not chunk.choices:
            continue

        content = chunk.choices[0].delta.content

        if content is None:
            continue

        parts.append(content)
        print(content, end="", flush=True)

    print()
    return "".join(parts)
```

在已有项目中，可以这样获取最终字符串：

```python
answer = collect_stream(
    client,
    model_id,
    "请写一个 Python 列表推导式示例。",
)

print("收到的正文字符数：", len(answer))
```

这里的 `answer` 保存的是当前函数从流中收集到的正文。`len(answer)` 统计 Python 字符串长度，不代表模型计费使用的 Token 数量。

另外，函数直接保留了遍历过程中可能出现的异常。如果请求在中途发生异常，函数不会把已经收到的部分文字作为正常返回值交给调用方。生产项目如需保留中断前的内容，应当另外记录其未完成状态。

## 第五步：用本地模拟数据验证拼接逻辑

如果不确定问题来自接口返回还是自己的字符串处理代码，可以先运行一个不依赖网络、不需要 API Key 的本地测试。

下面使用 Python 标准库中的 `SimpleNamespace` 模拟本文需要访问的属性结构。它不是完整的 SDK 响应对象，只用于验证字段读取和字符串拼接逻辑。

```python
from types import SimpleNamespace


def make_chunk(content):
    delta = SimpleNamespace(content=content)
    choice = SimpleNamespace(delta=delta)
    return SimpleNamespace(choices=[choice])


chunks = [
    make_chunk(None),
    make_chunk("Hello"),
    make_chunk(" "),
    make_chunk("Python"),
    make_chunk("\n"),
    make_chunk("  第二行"),
    make_chunk(""),
    make_chunk(None),
    SimpleNamespace(choices=[]),
]

parts = []

for chunk in chunks:
    if not chunk.choices:
        continue

    content = chunk.choices[0].delta.content

    if content is not None:
        parts.append(content)

answer = "".join(parts)

assert answer == "Hello Python\n  第二行"
print(repr(answer))
```

预期输出：

```text
'Hello Python\n  第二行'
```

这个本地测试覆盖了五类容易遗漏的内容：`None`、独立空格、换行符、空字符串和空候选列表。

如果断言通过，说明这段拼接逻辑能够正确处理上述模拟输入。如果真实请求的显示效果仍然不同，可以进一步检查收到的文本片段，以及后续页面渲染或存储过程中是否修改了正文。

## 第六步：检查是否错误地清理了文本片段

处理流式输出时，一个容易忽略的问题是对每个分块单独执行 `strip()`。

例如下面的代码虽然能够拼接字符串，但可能破坏原始格式：

```python
parts = ["Hello", " ", "Python", "\n", "  第二行"]

result = "".join(part.strip() for part in parts)
print(repr(result))
```

输出为：

```text
'HelloPython第二行'
```

独立空格、换行符和行首缩进都被删除了。

更合适的做法是保留每个文本分块原有的字符：

```python
parts = ["Hello", " ", "Python", "\n", "  第二行"]

result = "".join(parts)
print(repr(result))
```

输出为：

```text
'Hello Python\n  第二行'
```

如果业务确实需要删除整段回答首尾的空白，可以在拼接完成后再决定是否处理，而不是对每个分块分别清理。对于代码、Markdown 表格和需要保留缩进的内容，建议优先保留原文。

## 常见问题

### 1. 为什么第一个分块的 delta.content 是 None？

流式响应中的 `delta` 不一定携带正文。例如，某个分块可能提供角色信息而没有新增文本。官方类型定义允许 `content` 为空，因此不能仅凭第一个分块的值判断整次请求失败。

正确做法是继续遍历后面的分块，只在收到文本时更新显示内容。

### 2. delta.content 是空字符串和 None 有什么区别？

`None` 表示当前读取到的字段没有字符串值，而 `""` 本身是一个长度为零的字符串。

如果只需要显示最终正文，两者通常都不会产生可见文字。但在排查实际返回内容时，可以使用 `repr()` 区分空字符串、空格和换行符：

```python
print(repr(content))
```

调试时应注意响应内容可能包含业务数据，不要直接公开未经处理的日志。

### 3. 为什么已经收到回答，最后却出现 IndexError？

如果代码每次都直接执行 `chunk.choices[0]`，那么遇到空候选列表时就可能触发索引越界。

在访问第一个候选项之前增加以下判断：

```python
if not chunk.choices:
    continue
```

这与判断 `delta.content` 是否为空是两个不同的步骤：前者确认候选项存在，后者确认候选项中存在可读取的正文。

### 4. 可以只读取最后一个分块来获得完整回答吗？

不建议这样做。`delta.content` 表示当前分块携带的文本增量，并不保证最后一个分块包含此前生成的所有文字。

如果需要保存完整回答，应在遍历过程中持续收集文本，最后统一使用 `"".join(parts)` 合并。

### 5. 为什么遍历结束后拼接出来的字符串仍然为空？

先检查是否实际收到分块，再检查分块中是否存在候选项，以及候选项中的 `delta.content` 是否包含文本。

部分响应可能携带其他类型的信息，而不是普通正文。本文的收集函数只处理文本，因此空字符串只能说明没有收集到可见正文，不能单独证明整个接口没有返回任何数据。

### 6. 一个分块是否等于一个 Token？

不能根据分块数量直接推算 Token 数量。本文读取的是流式响应中的文本片段，分块边界与计费用的 Token 单位不应混为一谈，也不要用循环次数替代正式的用量统计。

## 参考资料

- [OpenAI 官方 API 参考：Chat Completions Streaming events](https://developers.openai.com/api/reference/resources/chat/subresources/completions/streaming-events)
- [OpenAI Python SDK 官方示例：普通请求与流式文本读取](https://github.com/openai/openai-python/blob/main/examples/demo.py)
- [OpenAI Python SDK 官方源码：ChatCompletionChunk 与 ChoiceDelta 类型定义](https://github.com/openai/openai-python/blob/main/src/openai/types/chat/chat_completion_chunk.py)
- [OpenAI Python SDK 官方示例：流式响应迭代](https://github.com/openai/openai-python/blob/main/examples/streaming.py)

## 关于 犀速-AI

犀速-AI 提供 OpenAI 兼容 API 接入服务，本仓库整理 Python、Node.js 等开发环境中的接口调用示例与常见问题排查方法。访问[官方网站](https://xisu.ai/)了解服务信息，具体模型支持与接口配置以平台实际说明为准。