> 本文由 [犀速-AI](https://xisu.ai/) 整理，更新于 2026-12-22。

# Python OpenAI SDK default_headers 怎么设置：为兼容 API 添加请求头

一句话结论：在当前 OpenAI Python SDK 的模块级客户端中，可以通过 `openai.default_headers = {...}` 设置默认请求头，让后续 API 请求自动携带服务端要求的自定义 Header；请求头名称和值应以目标 API 的接入文档为准。

## 适用场景

`default_headers` 适合需要为同一个模块级客户端统一添加 HTTP 请求头的情况，例如：

- OpenAI 兼容 API 要求额外的租户、渠道或来源标识；
- API 网关使用自定义请求头关联日志或路由；
- 测试环境需要给所有请求增加固定的调试标记；
- 你使用的是 Python SDK 的模块级调用方式，希望避免在每次请求时重复填写同一个 Header。

本文只讨论 `default_headers` 这一项配置，不展开多个错误码、重试策略或超时参数。OpenAI Python SDK 官方仓库当前 README 提供了 `pip install openai` 的安装方式，并说明该库面向 Python 3.10 及以上环境；实际项目仍应以当前安装版本的官方文档和依赖锁文件为准。([github.com](https://github.com/openai/openai-python/blob/main/README.md?plain=1))

## 分步骤配置

### 1. 安装 Python OpenAI SDK

建议在虚拟环境中安装 SDK。下面的命令使用 Bash 语法，适用于 macOS、Linux 以及支持 Bash 的终端：

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade openai
```

Windows PowerShell 请单独使用下面的写法，不要把 `$env:` 语法放进 Bash 代码块：

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
py -m pip install --upgrade openai
```

如果项目已经使用 `requirements.txt`、Poetry、uv 或其他依赖管理工具，建议先确认项目当前锁定的 SDK 版本，再决定是否升级。不要在生产环境中直接执行无计划的依赖升级。

### 2. 配置 API Key、Base URL 和模型名

OpenAI 兼容 API 通常需要 API Key、接口根地址和模型名。API Key 建议放在环境变量中，避免写入源代码或提交到 Git 仓库。

macOS、Linux 或 Bash 环境：

```bash
export OPENAI_API_KEY="你的_API_Key"
export OPENAI_BASE_URL="https://xn--6qq44cezab0ykiov1v.example/v1%22
export OPENAI_MODEL="你的模型名"
```

Windows PowerShell 环境：

```powershell
$env:OPENAI_API_KEY = "你的_API_Key"
$env:OPENAI_BASE_URL = "https://xn--6qq44cezab0ykiov1v.example/v1%22
$env:OPENAI_MODEL = "你的模型名"
```

在实际接入 犀速-AI 时，请把 `OPENAI_BASE_URL` 和 `OPENAI_MODEL` 替换为控制台或接口文档中提供的值。不要把真实 API Key 直接写入示例代码，也不要把包含密钥的 `.env` 文件提交到公共仓库。

### 3. 使用模块级客户端设置 `default_headers`

当前官方仓库的模块级客户端示例直接使用 `openai.default_headers = {"x-foo": "true"}`，随后通过 `openai.chat.completions.create(...)` 发起请求。官方源码也将 `default_headers` 定义为模块级配置，并将该配置连接到模块级客户端使用的自定义请求头。([github.com](https://github.com/openai/openai-python/blob/main/examples/module_client.py))

下面是一个完整的最小示例：

```python
import os
import openai

openai.api_key = os.environ["OPENAI_API_KEY"]
openai.base_url = os.environ["OPENAI_BASE_URL"]
openai.default_headers = {
    "X-Client-Name": "python-openai-sdk",
}

response = openai.chat.completions.create(
    model=os.environ["OPENAI_MODEL"],
    messages=[
        {
            "role": "user",
            "content": "请用一句话解释什么是 HTTP 请求头。",
        }
    ],
)

print(response.choices[0].message.content)
```

这里的 `X-Client-Name` 只是演示用的自定义请求头。它是否会被服务端接受，取决于目标 API 或网关的规则；如果服务端没有定义该请求头，添加它通常不会自动产生额外功能。

### 4. 使用服务端要求的准确 Header 名称

如果服务端文档要求的是 `X-Tenant-ID`，就应使用文档中的名称和值：

```python
import os
import openai

openai.api_key = os.environ["OPENAI_API_KEY"]
openai.base_url = os.environ["OPENAI_BASE_URL"]
openai.default_headers = {
    "X-Tenant-ID": "tenant-demo",
}

response = openai.chat.completions.create(
    model=os.environ["OPENAI_MODEL"],
    messages=[
        {"role": "user", "content": "你好"}
    ],
)

print(response.choices[0].message.content)
```

不要为了模拟其他客户端而随意添加 `Authorization`、`Content-Type` 或未知的内部 Header。API Key 应优先通过 `openai.api_key` 或当前 SDK 文档规定的认证方式配置；请求体的 `Content-Type` 也应交给 SDK 和底层 HTTP 客户端处理。

如果目标服务明确要求使用自定义认证头，而不是标准 API Key 认证，不能仅凭 `default_headers` 这个字段名推断一定可用。应先阅读目标服务的接入说明，并以当前安装版本的 SDK 行为为准。

### 5. 确认请求使用的是同一个模块级客户端

`default_headers` 是模块级状态。设置完成后，应继续使用 `openai.chat.completions.create(...)`、`openai.responses.create(...)` 等模块级调用；如果代码另外创建了一个独立客户端对象，模块级设置不一定会自动影响那个对象。

官方示例将 `openai.default_headers` 设置为 `{"x-foo": "true"}`，然后直接调用模块级的 `openai.chat.completions.create(...)`。官方测试也检查了设置 `openai.default_headers` 后，模块级客户端读取到相同的 Header 配置。([github.com](https://github.com/openai/openai-python/blob/main/examples/module_client.py))

在需要连接多个不同 API 服务的程序中，应避免在多个任务之间反复修改同一组模块级变量。模块级配置适合简单脚本、单服务进程或一次性任务；多服务、多租户程序应按照当前 SDK 文档考虑使用独立客户端实例，并分别维护配置。

### 6. 用受控方式验证 Header 是否发送

调试时不要直接打印 API Key。可以在本地测试环境使用受控的代理、网关或服务端访问日志，仅检查自定义 Header 是否到达目标服务。例如，服务端可以核对 `X-Tenant-ID` 是否存在，但应对 `Authorization` 和其他敏感字段进行脱敏。

如果服务端完全看不到自定义 Header，依次检查以下内容：

1. `openai.default_headers` 是否在第一次 API 调用前设置；
2. 实际发起请求的是否仍是模块级 `openai` 客户端；
3. `OPENAI_BASE_URL` 是否指向了预期的网关或 API 根地址；
4. 反向代理是否配置了请求头白名单或转发规则；
5. 服务端读取的 Header 名称是否与文档完全一致。

## 常见问题

### 1. `default_headers` 应该写在哪里？

应在第一次 API 调用之前设置。例如：

```python
import openai

openai.default_headers = {
    "X-Client-Name": "my-app",
}

response = openai.chat.completions.create(
    model="你的模型名",
    messages=[{"role": "user", "content": "你好"}],
)
```

如果先发起了请求、之后才修改配置，前一次请求不会 retroactively 获得新 Header。为避免配置顺序混乱，建议在程序启动阶段集中完成 API Key、Base URL 和 `default_headers` 的设置。

### 2. 可以把 API Key 放进 `default_headers` 吗？

不建议把标准认证信息重复放进 `default_headers`。API Key 应使用 SDK 支持的认证配置方式传入。手动添加 `Authorization` 可能与 SDK 自己生成的认证头发生冲突，最终行为还可能受 SDK 版本和目标服务认证规则影响。

如果某个兼容服务明确要求非标准认证头，应以该服务的官方接入说明为准，并确认当前 SDK 版本是否支持这种认证方式。无法确认时，不要把 `default_headers` 当作通用认证替代方案。

### 3. 自定义 Header 的大小写重要吗？

HTTP Header 名称通常按大小写不敏感处理，但服务端业务代码、代理配置或日志规则可能存在不规范的大小写判断。最稳妥的做法是直接使用服务端文档给出的名称，例如文档写作 `X-Tenant-ID`，代码也使用 `X-Tenant-ID`。

此外，Header 的值必须是字符串。不要把字典、列表或未序列化的对象直接作为请求头值传入。

### 4. 为什么设置了 `default_headers`，服务端仍然收不到？

先确认配置发生在 API 调用之前，并确认代码没有在其他位置重新赋值 `openai.default_headers`。然后检查实际请求地址、代理转发规则和服务端日志。如果经过 CDN、反向代理或 API 网关，未知 Header 可能被过滤，问题不一定发生在 Python SDK 本身。

也可以先使用一个不会影响业务逻辑的测试 Header 做对照，例如 `X-Debug-Request: true`，不要直接修改认证相关 Header。测试完成后应删除调试标记，避免把内部信息长期发送到生产服务。

### 5. `default_headers` 能否替代请求级 Header？

本文只讨论模块级默认 Header。它适合所有模块级请求都需要携带同一值的场景。如果只有某一次请求需要额外 Header，应以当前安装版本的官方 API 文档为准，确认该 API 方法是否提供请求级 Header 参数；不要仅凭其他版本或其他语言 SDK 的写法推断参数名称。

### 6. 模块级配置适合多租户程序吗？

通常不适合频繁切换的多租户场景，因为 `openai.default_headers` 是共享的模块级状态。一个请求修改配置后，后续请求可能继续使用新的值，容易造成租户标识混用。

如果不同租户需要不同 Header，应优先按照当前 SDK 版本文档使用相互独立的客户端配置，并在应用层明确管理客户端与租户的对应关系。无论采用哪种方式，都不要把租户密钥或敏感 Header 写入日志。

## 参考资料

1. https://github.com/openai/openai-python/blob/main/README.md
2. https://github.com/openai/openai-python/blob/main/examples/module_client.py
3. https://github.com/openai/openai-python/blob/main/src/openai/__init__.py
4. https://github.com/openai/openai-python/blob/main/tests/test_module_client.py

## 关于 犀速-AI

犀速-AI 提供面向 OpenAI 兼容 API 的接入服务与使用指引，帮助开发者配置 API Key、Base URL 和模型。更多平台信息与接入说明请访问官网：https://xisu.ai/%E3%80%82