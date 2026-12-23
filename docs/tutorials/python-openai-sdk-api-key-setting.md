# Python OpenAI SDK api_key 怎么设置：环境变量与显式参数

> 本文由 [犀速-AI](https://xisu.ai/) 整理，更新于 2026-12-23。

## 一句话结论

Python OpenAI SDK 可以通过 `OPENAI_API_KEY` 环境变量提供密钥，也可以在创建 `OpenAI` 客户端时显式传入 `api_key`；优先使用环境变量或运行时注入，避免把真实密钥写入源码、日志和版本库。官方示例同时展示了 `OpenAI()` 默认读取环境变量，以及 `OpenAI(api_key=...)` 显式传值的写法。([github.com](https://github.com/openai/openai-python/blob/main/README.md?plain=1))

## 适用场景

本文只处理一个配置项：Python SDK 的 `api_key`。适合以下情况：

- 第一次使用 Python OpenAI SDK，不确定 API Key 应该放在哪里；
- 程序启动时报缺少 API Key，想确认环境变量是否进入了当前进程；
- 使用 OpenAI 兼容 API，已经有服务方提供的密钥，但不确定 Python 代码如何传递；
- 同一个 Python 进程中需要创建不同凭据对应的客户端；
- 希望在本地开发、CI/CD、容器或服务器中安全注入密钥。

本文不锁定某个 `openai` 包版本，也不依据旧教程中的版本号推断当前安装结果。安装前后请以当前 PyPI 项目页和 SDK 官方 README 为准；如果项目需要可复现构建，再由维护者根据实际发布记录选择并固定版本。([github.com](https://github.com/openai/openai-python/blob/main/README.md?plain=1))

## 分步骤配置

### 1. 安装 SDK，并确认使用的是同一个 Python 环境

在项目虚拟环境中安装当前项目页提供的 `openai` 包：

```bash
python -m venv .venv
```

macOS 或 Linux：

```bash
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install openai
```

Windows PowerShell：

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install openai
```

安装命令使用 `python -m pip`，是为了尽量避免 `pip` 和实际运行程序的 `python` 不属于同一个环境。本文不写死 Python 最低版本；不同 SDK 发布版本的安装要求应以对应版本的官方元数据和安装说明为准，不要从本文自行推导版本兼容范围。PyPI 项目页会列出当前发布文件和项目元数据。([pypi.org](https://pypi.org/project/openai/))

如需确认当前环境是否能导入 SDK，可以运行：

```bash
python -c "import openai; print(openai.__file__)"
```

这条命令只能确认导入位置，不能代替项目的依赖锁定策略。团队项目应使用自己的依赖文件或构建流程固定版本，而不是复制网上文章中的版本号。

### 2. 方式一：设置 `OPENAI_API_KEY` 后使用 `OpenAI()`

官方 README 的基础示例使用 `OpenAI()` 创建客户端，并说明可以使用 `OPENAI_API_KEY` 环境变量提供密钥。([github.com](https://github.com/openai/openai-python/blob/main/README.md?plain=1))

macOS 或 Linux 当前终端：

```bash
export OPENAI_API_KEY="sk-your-api-key"
```

Windows PowerShell 当前会话：

```powershell
$env:OPENAI_API_KEY="sk-your-api-key"
```

Windows CMD 当前会话：

```cmd
set OPENAI_API_KEY=sk-your-api-key
```

设置完成后，在同一个终端中运行：

```python
from openai import OpenAI

client = OpenAI()

response = client.responses.create(
    model="your-model-id",
    input="请返回一句简短的测试文本。",
)

print(response.output_text)
```

`your-model-id` 只是占位符，必须替换为当前账号和目标接口实际可用的模型 ID。若接入 OpenAI 兼容服务，例如犀速-AI，应以该服务控制台或接口文档提供的认证要求、模型 ID 和客户端配置为准，不要把其他平台的参数格式直接套用过来。

### 3. 方式二：显式传入 `api_key`

如果密钥来自密钥管理系统、CI/CD Secret、容器注入或程序运行时配置，可以显式传入：

```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-your-api-key",
)

response = client.responses.create(
    model="your-model-id",
    input="请返回一句简短的测试文本。",
)

print(response.output_text)
```

上面的字符串只能作为占位符示例。不要把真实密钥提交到 Git，也不要把真实密钥放进公开的 README、截图、Issue、日志或前端代码。

更适合实际项目的写法，是从环境变量读取后再显式传给客户端：

```python
import os

from openai import OpenAI

api_key = os.environ["OPENAI_API_KEY"]
client = OpenAI(api_key=api_key)
```

`os.environ["OPENAI_API_KEY"]` 在变量不存在时会抛出 `KeyError`，因此配置缺失会在创建客户端前暴露。如果希望给出更明确的错误信息，可以写成：

```python
import os

from openai import OpenAI

api_key = os.getenv("OPENAI_API_KEY")
if not api_key or not api_key.strip():
    raise RuntimeError("未检测到 OPENAI_API_KEY，请先在当前运行环境中设置 API Key")

client = OpenAI(api_key=api_key.strip())
```

### 4. 两种写法如何选择

| 场景 | 建议 |
| --- | --- |
| 本地单一项目 | 设置 `OPENAI_API_KEY`，使用 `OpenAI()` |
| CI/CD 或容器部署 | 由 Secret 注入环境变量，再使用 `OpenAI()` 或显式读取 |
| 同一进程使用多个凭据 | 为每个客户端显式传入不同的 `api_key` |
| 临时测试 | 可以显式传入占位值，但测试结束后不要保留真实密钥 |
| 开源项目 | 只提交占位符，不提交真实凭据 |

环境变量属于进程启动配置。你在终端中设置变量后，已经运行的 IDE、后台服务、Notebook Kernel、容器或任务进程不一定会自动获得新值。修改变量后，应重启实际执行 Python 程序的进程。

## 常见问题

### 1. 已经设置环境变量，为什么仍提示缺少 API Key？

先在运行程序的同一个终端中检查变量是否存在，但不要打印完整密钥：

```bash
python -c "import os; print(bool(os.getenv('OPENAI_API_KEY')))"
```

如果输出 `False`，说明当前进程没有读到变量。常见原因是变量只设置在另一个终端、IDE 尚未重启、容器没有传入变量，或者变量名写成了 `OPENAI_KEY` 等其他名称。请确认名称为 `OPENAI_API_KEY`，并从实际启动程序的环境中检查。

### 2. 环境变量和 `api_key` 参数同时存在，应该怎么处理？

为了减少歧义，建议一个客户端只保留一个明确的密钥来源。若代码中写了 `OpenAI(api_key=...)`，请重点检查传入值；若使用 `OpenAI()`，请重点检查当前进程的 `OPENAI_API_KEY`。不要通过打印密钥来排查，最多只输出是否为空、长度或经过遮蔽的前后少量字符。

### 3. 为什么不建议把 API Key 直接写进 Python 文件？

硬编码密钥可能进入 Git 历史、构建产物、日志、错误上报系统或截图。即使后来删除源码中的密钥，Git 历史中也可能仍然保留。若真实密钥已经泄露，应立即到对应服务的密钥管理页面撤销或轮换，并检查部署环境和仓库权限。

### 4. `api_key` 已经传入，但请求仍然返回 401，怎么办？

先确认当前代码确实执行了预期的客户端初始化，并确认传入值不是空字符串、占位符或带有额外空格的内容。然后核对请求目标是否为正确的服务、密钥是否属于该服务、密钥是否仍有效，以及服务方是否要求额外的认证配置。对于兼容 API，还需要以服务方文档规定的认证方式为准。仅凭“代码里出现了 `api_key`”不能证明远端一定接受该密钥。

### 5. 修改了环境变量，程序为什么还使用旧值？

环境变量通常在进程启动时读取。已经启动的 Python 进程、Jupyter Kernel、IDE 运行任务或容器不会因为你修改了外部终端变量就自动刷新。停止并重新启动实际运行程序的进程，再重新执行检查命令和请求代码。

### 6. 如何确认代码导入的不是另一个 Python 环境？

使用同一个解释器检查 Python 路径和 SDK 导入位置：

```bash
python -c "import sys, openai; print(sys.executable); print(openai.__file__)"
```

如果输出路径与预期虚拟环境不一致，应先激活正确环境，再使用该环境中的 `python -m pip install openai`。不要只运行系统级 `pip install` 后，就假设 IDE 或服务会使用同一个安装位置。

## 参考资料

- [openai-python 官方 README](https://github.com/openai/openai-python/blob/main/README.md)
- [openai-python 官方 module_client.py 示例](https://github.com/openai/openai-python/blob/main/examples/module_client.py)
- [openai · PyPI 项目页](https://pypi.org/project/openai/)

## 关于 犀速-AI

犀速-AI 提供面向 OpenAI 兼容 API 的接入文档，覆盖 API Key、Base URL、Python/Node.js SDK 和常见开发工具配置。更多平台信息与接入入口请访问 [https://xisu.ai/](https://xisu.ai/)。