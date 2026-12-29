> 本文由 [犀速-AI](https://xisu.ai/) 整理，更新于 2026-12-29。

# Node.js OpenAI SDK OPENAI_BASE_URL 不生效：环境变量与 baseURL 配置核查

## 一句话结论

Node.js OpenAI SDK 会把 `OPENAI_BASE_URL` 作为 `baseURL` 的默认值，但只有在创建客户端时没有显式传入 `baseURL` 的情况下才会读取它；如果仍然请求到默认地址，优先检查环境变量是否在启动进程前生效、变量名是否拼写正确，以及代码中是否存在显式 `baseURL` 配置。官方文档将 `OPENAI_BASE_URL` 与客户端选项 `baseURL` 对应起来，并说明环境变量只在相应选项未提供时作为默认值使用。 ([github.com](https://github.com/openai/openai-node/blob/main/docs/authentication.md))

## 适用场景

本文只处理一个问题：**Node.js OpenAI SDK 中设置了 `OPENAI_BASE_URL`，但请求似乎没有发往预期的 OpenAI 兼容 API 地址**。

适合以下情况：

- 使用 JavaScript 或 TypeScript 编写 Node.js 服务端程序；
- 通过 OpenAI 官方 JavaScript / TypeScript SDK 创建 `OpenAI` 客户端；
- 需要把请求发送到 OpenAI 兼容网关或自建兼容服务；
- 不确定环境变量是否被 Node.js 进程读取；
- 代码中同时出现了 `OPENAI_BASE_URL` 和 `baseURL`，无法判断哪一处配置生效。

本文不讨论具体模型是否可用、账户余额、网络测速或不同平台的价格，也不绑定某个未经核实的 SDK 版本。SDK 的 `main` 分支文档显示，`OPENAI_API_KEY`、`OPENAI_BASE_URL` 等环境变量会为对应的客户端选项提供默认值；实际项目应以当前安装版本的官方文档和类型定义为准。 ([github.com](https://github.com/openai/openai-node/blob/main/docs/authentication.md))

## 分步骤核查

### 第 1 步：确认安装的是官方 `openai` 包

在项目目录执行：

```bash
npm install openai
```

然后确认代码使用的是官方包导出的客户端：

```js
import OpenAI from 'openai';
```

如果项目使用 CommonJS，也可以写成：

```js
const OpenAI = require('openai');
```

不要只根据包名判断行为。若项目中存在多个锁文件、多个工作目录或全局安装包，实际运行的依赖可能不是你刚刚检查的目录中的依赖。建议在项目目录执行脚本，并通过包管理器查看当前项目解析到的 `openai` 包。

### 第 2 步：在启动客户端前打印环境变量

先不要直接调用 API，创建客户端之前增加一次非敏感信息检查：

```js
import OpenAI from 'openai';

const baseURL = process.env.OPENAI_BASE_URL;
const apiKey = process.env.OPENAI_API_KEY;

console.log({
  baseURL,
  hasApiKey: Boolean(apiKey),
});

const client = new OpenAI();
```

这里不要打印完整 API Key，只输出布尔值即可。官方 Node.js SDK 会自动读取 `OPENAI_API_KEY`，并把 `OPENAI_BASE_URL` 作为备用的兼容 API 地址配置；对应的客户端显式选项分别是 `apiKey` 和 `baseURL`。 ([github.com](https://github.com/openai/openai-node/blob/main/docs/authentication.md))

如果 `baseURL` 输出为 `undefined`，问题发生在 SDK 创建客户端之前，常见原因包括：

1. 变量没有导出到当前终端会话；
2. 变量名写成了 `OPENAI_BASEURL`、`OPENAI_BASE-URL` 或其他形式；
3. 在 Windows、macOS、Linux 或容器中使用了不适用的设置命令；
4. 修改环境变量后没有重新启动 Node.js 进程；
5. 使用 `.env` 文件，但程序没有在读取环境变量前加载它。

### 第 3 步：分别检查不同系统的环境变量设置

#### macOS、Linux 或类 Unix Shell

当前终端临时设置：

```bash
export OPENAI_API_KEY='your-api-key'
export OPENAI_BASE_URL='https://your-compatible-endpoint.example/v1'
node app.mjs
```

也可以单次设置并启动：

```bash
OPENAI_API_KEY='your-api-key' OPENAI_BASE_URL='https://your-compatible-endpoint.example/v1' node app.mjs
```

#### Windows PowerShell

```powershell
$env:OPENAI_API_KEY = "your-api-key"
$env:OPENAI_BASE_URL = "https://your-compatible-endpoint.example/v1%22
node app.mjs
```

#### Windows CMD

```bat
set OPENAI_API_KEY=your-api-key
set OPENAI_BASE_URL=https://your-compatible-endpoint.example/v1
node app.mjs
```

设置完成后，必须在同一个终端窗口中启动 Node.js。如果已经打开了开发服务器，修改变量后应停止并重新运行，否则旧进程不会自动获得新的环境变量值。

### 第 4 步：用显式 `baseURL` 排除环境变量问题

为了区分“环境变量没有传入”和“SDK 请求行为异常”，可以暂时把地址直接传给客户端：

```js
import OpenAI from 'openai';

const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
  baseURL: 'https://your-compatible-endpoint.example/v1',
});
```

如果显式配置可以工作，而只使用 `new OpenAI()` 时不工作，说明请求代码本身大概率没有问题，应继续检查进程环境变量、启动脚本和部署平台配置。

以犀速-AI 的 OpenAI 兼容 API 接入为例，应将平台提供的 Base URL 填入 `OPENAI_BASE_URL`，将 API Key 放入 `OPENAI_API_KEY`，然后再运行最小请求。不要把带有真实密钥的配置提交到 Git 仓库，也不要把密钥写入前端代码。

官方文档给出的客户端配置方式也是通过 `baseURL` 传入地址；环境变量方式则作为对应选项未显式提供时的默认配置。换句话说，以下两种方式不要混用成互相矛盾的值：

```js
// 方式 A：完全依赖环境变量
const client = new OpenAI();
```

```js
// 方式 B：显式传入客户端配置
const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
  baseURL: process.env.OPENAI_BASE_URL,
});
```

如果代码写成下面这样，显式值会覆盖环境变量提供的地址：

```js
const client = new OpenAI({
  baseURL: 'https://another-endpoint.example/v1',
});
```

因此，排查时应搜索整个项目中的 `new OpenAI(` 和 `baseURL`，确认没有配置文件、工厂函数或测试代码传入另一地址。

### 第 5 步：运行一个最小 Chat Completions 请求

为了只验证 Base URL 和 API Key，不要一开始加入流式输出、代理、重试、自定义请求头或复杂业务逻辑。可以使用下面的最小示例：

```js
import OpenAI from 'openai';

const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
  baseURL: process.env.OPENAI_BASE_URL,
});

async function main() {
  const response = await client.chat.completions.create({
    model: 'your-model-name',
    messages: [
      { role: 'user', content: 'Reply with exactly: OK' },
    ],
  });

  console.log(response.choices[0]?.message?.content ?? '');
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

其中 `your-model-name` 必须替换为目标兼容服务实际支持的模型名称。不要把官方示例中的模型名称直接当作所有兼容服务都支持的名称。官方 Node.js 示例使用 `client.chat.completions.create()` 发起请求，并从 `choices[0].message.content` 读取非流式结果；本文只保留这一调用结构，模型名称交由目标服务确认。 ([github.com](https://github.com/openai/openai-node/blob/main/examples/chat-completions/demo.ts))

### 第 6 步：需要时打开 SDK 调试日志

如果地址和密钥都确认无误，但仍无法判断请求路径，可以临时设置：

```bash
export OPENAI_LOG=debug
node app.mjs
```

或者在客户端中设置：

```js
const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
  baseURL: process.env.OPENAI_BASE_URL,
  logLevel: 'debug',
});
```

官方配置文档说明，`OPENAI_LOG` 可以控制诊断日志，也可以通过 `logLevel` 客户端选项配置；调试日志可能包含请求和响应正文，因此只建议在本地排查时短暂使用，并注意不要把日志直接上传到公开渠道。 ([github.com](https://github.com/openai/openai-node/blob/main/docs/configuration.md))

### 第 7 步：确认请求失败类型，而不是只看“没有响应”

可以使用 `try...catch` 输出 SDK 暴露的状态信息：

```js
try {
  const response = await client.chat.completions.create({
    model: 'your-model-name',
    messages: [{ role: 'user', content: 'Reply with exactly: OK' }],
  });

  console.log(response.choices[0]?.message?.content ?? '');
} catch (error) {
  if (error instanceof OpenAI.APIError) {
    console.error({
      status: error.status,
      name: error.name,
      requestID: error.requestID,
      message: error.message,
    });
  } else {
    console.error(error);
  }
}
```

官方配置文档列出了 SDK 对常见 HTTP 状态的错误类型映射，例如 401 对应认证错误、404 对应资源不存在、429 对应限流错误；没有收到 HTTP 响应时则属于连接错误。这样可以先区分“地址没有连通”和“已经到达服务但配置或权限不正确”。 ([github.com](https://github.com/openai/openai-node/blob/main/docs/configuration.md))

## 常见问题

### 1. `OPENAI_BASE_URL` 已经设置，为什么还是请求默认地址？

先确认代码是不是 `new OpenAI({ baseURL: '...' })`。显式 `baseURL` 会优先于环境变量提供的默认值。其次，在创建客户端之前打印 `process.env.OPENAI_BASE_URL`，确认 Node.js 进程确实读到了该变量。最后检查启动脚本、进程管理器和容器编排文件，因为你在终端设置的变量不一定会自动传入另一个运行环境。官方文档明确把环境变量描述为对应客户端选项未提供时使用的默认值。 ([github.com](https://github.com/openai/openai-node/blob/main/docs/authentication.md))

### 2. `new OpenAI()` 报缺少 `OPENAI_API_KEY`，但我只想测试 Base URL，怎么办？

标准客户端会自动读取 `OPENAI_API_KEY`，而 API Key 是客户端配置的一部分。进行兼容 API 测试时，应按照目标服务的要求配置 API Key；如果服务有自己的鉴权方式，应以该服务的官方接入说明为准。不要为了绕过初始化检查而把真实密钥硬编码进源代码，也不要在浏览器端暴露服务端密钥。官方认证文档明确建议将 API Key 保存在受信任的服务端环境中。 ([github.com](https://github.com/openai/openai-node/blob/main/docs/authentication.md))

### 3. Base URL 末尾是否必须加 `/v1`？

不能仅凭 SDK 统一推断。`baseURL` 应填写目标 OpenAI 兼容服务文档要求的 API 根地址；有的服务要求包含 `/v1`，有的网关可能已经把版本路径写入路由。若路径不正确，可能出现 404 或请求被转发到错误的后端。排查时应以目标服务提供的 Base URL 为准，不要自行重复拼接 `/v1`。

### 4. 设置了 `.env` 文件，为什么 `process.env.OPENAI_BASE_URL` 仍是 `undefined`？

`.env` 文件本身不会被所有 Node.js 程序自动读取。请确认项目使用的运行方式是否加载了环境文件，并确保加载动作发生在读取 `process.env` 之前。最直接的核查方法仍然是：在创建 `OpenAI` 客户端前打印 `process.env.OPENAI_BASE_URL`，如果没有值，就先解决环境文件加载或启动命令问题，而不是继续修改 API 调用代码。

### 5. 显式 `baseURL` 能工作，但环境变量方式不工作，是否说明 SDK 不支持环境变量？

不一定。官方文档明确列出 `OPENAI_BASE_URL` 是对应 `baseURL` 的环境变量默认值，因此更可能是环境变量没有进入当前进程，或者被显式客户端配置覆盖。可以先使用显式配置验证业务调用，再单独用最小脚本验证环境变量读取，避免把两个问题混在一起。 ([github.com](https://github.com/openai/openai-node/blob/main/docs/authentication.md))

### 6. 为什么请求地址正确，仍然返回 404？

本文只解决 Base URL 环境变量是否生效，不把 404 直接归因于地址问题。确认 Base URL 后，还要检查 `model` 是否是目标服务支持的名称、调用的资源路径是否被兼容服务实现，以及服务是否只支持 Chat Completions 或只支持 Responses API。模型名称和接口能力必须以目标服务的官方说明为准。

## 参考资料

- https://github.com/openai/openai-node/blob/main/docs/authentication.md
- https://github.com/openai/openai-node/blob/main/docs/configuration.md
- https://github.com/openai/openai-node/blob/main/examples/chat-completions/demo.ts

## 关于 犀速-AI

犀速-AI 提供面向 OpenAI 兼容 API 的接入服务与配置说明，适用于 Node.js、Python 及常见 AI 开发工具。

官网：https://xisu.ai/