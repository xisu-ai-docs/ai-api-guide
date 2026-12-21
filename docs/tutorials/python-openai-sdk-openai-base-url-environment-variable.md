> 本文由 [犀速-AI](https://xisu.ai/) 整理，更新于 2026-12-21。

# Python OpenAI SDK OPENAI_BASE_URL 怎么生效：环境变量与 base_url 配置教程

一句话结论：在 `OpenAI()` 或 `AsyncOpenAI()` 没有显式传入 `base_url` 时，openai-python 当前官方实现会读取 `OPENAI_BASE_URL`；如果同时传入了 `base_url`，应优先以代码中的显式配置为准。配置完成后，建议直接打印客户端的 `base_url`，不要只凭环境变量文件或启动命令判断请求会发往哪里。官方架构文档将路由顺序概括为“显式 `base_url`、`OPENAI_BASE_URL`、默认地址”。 ([github.com](https://github.com/openai/openai-python/blob/main/docs/architecture/security-model.md))

## 适用场景

本文只处理一个问题：**Python OpenAI SDK 如何读取 `OPENAI_BASE_URL`，以及环境变量没有生效时如何定位**。

适合以下场景：

- 使用 OpenAI 兼容 API，希望复用 `openai` Python SDK；
- 在本地开发、服务器、Docker 或 CI 中通过环境变量切换 API 地址；
- 同一份代码需要在官方 API、内部网关或兼容服务之间切换；
- 怀疑 SDK 仍在访问默认地址，而不是你配置的兼容 API 地址；
- 想确认 `base_url` 是否包含正确的路径前缀，例如 `/v1`。

本文以 **openai-python 官方 GitHub 仓库当前 `main` 分支文档和源码说明**为依据，不写入未从本次官方资料核实的 PyPI 具体版本号。若项目已经锁定某个版本，请以该版本对应的官方文档、源码和实际安装结果为准。官方 README 的 HTTP 客户端配置示例明确展示了通过 `base_url` 指定地址，同时注释说明也可以使用 `OPENAI_BASE_URL` 环境变量。 ([github.com](https://github.com/openai/openai-python/blob/main/README.md?plain=1))

## 分步骤配置

### 1. 先确认安装的是官方 Python SDK

在项目虚拟环境中安装或升级时，使用官方包名：

```bash
python -m pip install -U openai
```

安装后记录实际版本，便于排查不同版本之间的实现差异：

```bash
python -m pip show openai
```

本文不把某个未核实的版本号写进安装命令。对于生产项目，建议使用项目自己的锁定文件固定依赖，并在升级后重新阅读对应版本的官方文档。

### 2. 设置 API Key 与 OPENAI_BASE_URL

Linux、macOS 或其他兼容 POSIX Shell 的环境可以这样设置：

```bash
export OPENAI_API_KEY="你的 API Key"
export OPENAI_BASE_URL="https://api.example.com/v1%22
```

Windows PowerShell：

```powershell
$env:OPENAI_API_KEY = "你的 API Key"
$env:OPENAI_BASE_URL = "https://api.example.com/v1%22
```

`OPENAI_BASE_URL` 的值应当是 SDK 用来拼接 API 资源路径的基础地址。兼容服务通常会在基础地址中包含 `/v1`，但具体路径仍取决于服务端文档。不要直接把完整的 `/chat/completions` 或 `/responses` 请求路径写进 `OPENAI_BASE_URL`，否则 SDK 继续拼接资源路径时可能形成重复路径。

接入兼容服务时，应按照服务端提供的 Base URL、API Key 和模型名称填写。以犀速-AI为例，实际地址和模型名称请以账户控制台或服务文档中显示的值为准，不要把示例地址当成真实接口地址。

### 3. 使用不传 base_url 的客户端

如果希望由环境变量控制地址，可以在代码中不传 `base_url`：

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["OPENAI_API_KEY"],
)

print("实际 base_url:", client.base_url)
```

这里的验证重点是 `client.base_url`。如果输出的地址不是预期值，先不要执行模型请求，继续检查当前进程是否真的拿到了环境变量。

一个最小请求示例可以写成：

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["OPENAI_API_KEY"],
)

print("实际 base_url:", client.base_url)

response = client.chat.completions.create(
    model=os.environ["OPENAI_MODEL"],
    messages=[
        {"role": "user", "content": "请只回复：连接成功"},
    ],
)

print(response.choices[0].message.content)
```

在 Shell 中同时设置模型名称：

```bash
export OPENAI_MODEL="你的模型名称"
python main.py
```

模型名称不能根据 SDK 自动推断。应使用目标 API 服务实际支持的模型标识。

### 4. 用显式 base_url 覆盖环境变量

如果代码中传入 `base_url`，可以把地址固定在客户端配置里：

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["OPENAI_API_KEY"],
    base_url="https://api.example.com/v1%22,
)

print("实际 base_url:", client.base_url)
```

这种写法适合单个项目只连接一个固定服务的情况。它也能避免启动环境中残留的 `OPENAI_BASE_URL` 影响当前程序。根据官方架构文档，路由选择顺序是显式 `base_url` 优先，其次是 `OPENAI_BASE_URL`，最后才是默认 API 地址。 ([github.com](https://github.com/openai/openai-python/blob/main/docs/architecture/security-model.md))

如果希望保留环境变量配置，同时提供一个明确的默认值，可以使用 Python 自己读取环境变量：

```python
import os
from openai import OpenAI

base_url = os.environ.get("OPENAI_BASE_URL") or "https://api.example.com/v1%22

client = OpenAI(
    api_key=os.environ["OPENAI_API_KEY"],
    base_url=base_url,
)

print("实际 base_url:", client.base_url)
```

这里使用 `or` 是为了避免空字符串继续作为地址传入。环境变量被设置成空值时，最稳妥的做法仍然是删除该变量，或者在应用启动时主动校验并报错。

### 5. 在 AsyncOpenAI 中使用相同配置

异步客户端的地址配置思路相同：

```python
import asyncio
import os

from openai import AsyncOpenAI


async def main() -> None:
    async with AsyncOpenAI(
        api_key=os.environ["OPENAI_API_KEY"],
    ) as client:
        print("实际 base_url:", client.base_url)

        response = await client.chat.completions.create(
            model=os.environ["OPENAI_MODEL"],
            messages=[
                {"role": "user", "content": "请只回复：连接成功"},
            ],
        )

        print(response.choices[0].message.content)


asyncio.run(main())
```

官方 README 对同步和异步客户端都提供了独立的客户端配置方式；异步客户端应使用异步上下文管理器，或在程序结束前按该版本官方文档关闭客户端。本文只关注 `OPENAI_BASE_URL`，不对其他客户端参数作版本外推。 ([github.com](https://github.com/openai/openai-python/blob/main/README.md?plain=1))

### 6. 用一个诊断脚本确认环境变量是否进入当前进程

如果怀疑 `.env`、IDE、Docker 或进程管理器没有传递变量，可以先运行下面的脚本：

```python
import os
from openai import OpenAI

print("环境变量:", repr(os.environ.get("OPENAI_BASE_URL")))

client = OpenAI(
    api_key=os.environ.get("OPENAI_API_KEY", "placeholder"),
)

print("SDK base_url:", client.base_url)
```

`repr()` 可以区分以下情况：

- `None`：当前进程没有这个环境变量；
- `''`：变量存在，但值是空字符串；
- `'https://api.example.com/v1'%60%EF%BC%9A%E5%BD%93%E5%89%8D%E8%BF%9B%E7%A8%8B%E8%AF%BB%E5%88%B0%E4%BA%86%E5%85%B7%E4%BD%93%E5%9C%B0%E5%9D%80%E3%80%82

诊断时不要打印完整 API Key。只检查是否存在即可，例如：

```python
print("API Key 是否存在:", bool(os.environ.get("OPENAI_API_KEY")))
```

## 常见问题

### 1. 设置了 OPENAI_BASE_URL，但 client.base_url 仍然是默认地址，怎么办？

先确认环境变量是在**启动 Python 进程之前**设置的，并且设置变量的 Shell、IDE 运行配置和实际执行程序是同一个环境。建议按以下顺序检查：

```bash
printf '%s\n' "$OPENAI_BASE_URL"
python -c 'import os; print(repr(os.environ.get("OPENAI_BASE_URL")))'
```

如果第一条命令有值、第二条命令显示 `None`，说明变量没有传入当前 Python 进程。常见原因包括：在另一个终端设置、IDE 没有继承 Shell 环境、Docker 没有配置 `-e` 或 compose `environment`，以及使用了不同的虚拟环境。

如果 Python 能读到变量，但 `client.base_url` 仍不符合预期，检查代码是否显式传入了另一个 `base_url`。显式参数应优先于环境变量。 ([github.com](https://github.com/openai/openai-python/blob/main/docs/architecture/security-model.md))

### 2. OPENAI_BASE_URL 应该写到哪里？要不要带 /v1？

应写服务端提供的 API 基础地址，而不是某个具体操作的完整路径。是否带 `/v1` 取决于服务端的 OpenAI 兼容路由设计；官方 README 的自定义地址示例使用了带 `/v1` 的形式，官方架构说明也表示资源路径会合并到配置的基础地址。 ([github.com](https://github.com/openai/openai-python/blob/main/README.md?plain=1))

例如，下面这种通常是基础地址：

```text
https://api.example.com/v1
```

下面这种通常已经是具体资源路径，不应直接作为基础地址：

```text
https://api.example.com/v1/chat/completions
```

最终应以目标兼容服务的官方接口说明为准。如果出现 `/v1/v1`、`/chat/completions/chat/completions` 或类似 404，优先检查 Base URL 是否多写了资源路径。

### 3. 把 OPENAI_BASE_URL 设置成空字符串，会发生什么？

不要把该变量设置为空字符串。GitHub 上的官方仓库 issue 记录过空字符串环境变量导致默认地址回退行为出现问题的情况；后续讨论提到对空值处理进行了修复，但不同已安装版本的实际行为仍可能不同。因此，跨版本排查时不要假设所有版本都完全一致。更稳妥的处理是删除变量，而不是执行 `export OPENAI_BASE_URL=""`。 ([github.com](https://github.com/openai/openai-python/issues/2927))

Linux 或 macOS：

```bash
unset OPENAI_BASE_URL
```

PowerShell：

```powershell
Remove-Item Env:OPENAI_BASE_URL -ErrorAction SilentlyContinue
```

如果应用必须允许空配置，应在创建 SDK 客户端之前主动校验：

```python
import os

value = os.environ.get("OPENAI_BASE_URL")
if value == "":
    raise RuntimeError("OPENAI_BASE_URL 不能是空字符串")
```

### 4. 修改 OPENAI_BASE_URL 后，为什么程序仍然访问旧地址？

环境变量通常在客户端构造时被读取。若程序长期运行、热加载不完整，或者全局客户端已经创建，修改 Shell 中的变量不会自动改变已经存在的客户端。请重启 Python 进程，并在创建客户端后打印 `client.base_url`。

如果代码使用的是模块级客户端、依赖注入容器或 Web 服务的单例客户端，还要确认实际请求使用的就是刚刚检查过的那个客户端对象，而不是另一个初始化较早的实例。

### 5. 如何确认不是代理或 DNS 把请求转到了别处？

先分层确认：

1. 打印 `client.base_url`，确认 SDK 目标地址；
2. 检查系统代理、HTTP 客户端自定义配置和容器网络配置；
3. 查看服务端日志或网关请求日志；
4. 不要在日志中输出 API Key、Authorization 请求头或完整敏感 URL。

`OPENAI_BASE_URL` 只负责客户端的 API 地址配置，不等同于 HTTP 代理配置，也不能替代 TLS、DNS 或网络连通性排查。官方架构文档将 API origin 与 HTTP transport 分开描述，说明基础地址和网络传输层是不同配置面。 ([github.com](https://github.com/openai/openai-python/blob/main/docs/architecture/security-model.md))

## 参考资料

- https://github.com/openai/openai-python/blob/main/README.md
- https://github.com/openai/openai-python/blob/main/docs/architecture/security-model.md
- https://github.com/openai/openai-python/issues/2927

## 关于 犀速-AI

犀速-AI 提供面向 OpenAI 兼容 API 的接入说明，覆盖 Base URL、API Key、Python/Node.js SDK 以及常见开发工具配置。更多平台信息与接入入口请访问 [https://xisu.ai/](https://xisu.ai/)。