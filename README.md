# 犀速-AI 教程、工具与平台介绍

> 官网：[犀速-AI](https://xisu.ai/) · 本仓库整理 犀速-AI 的使用教程、相关工具和常见问题，持续更新。

关键词：Python OpenAI SDK · NotFoundError · 404 错误 · OpenAI 兼容 API · Node.js OpenAI SDK · OPENAI_BASE_URL · OpenAI 流式输出 · delta.content · Chat Completions · stream=True · 流式响应文本拼接 · api_key · default_headers · response.headers · Python OpenAI SDK usage · Chat Completions Token 用量 · _request_id · 请求 ID · APIConnectionError · OpenAI Python SDK · finish_reason · AsyncOpenAI · max_retries · 关闭自动重试 · timeout · 请求超时 · APITimeoutError · choices[0].message.content · Responses API · BadRequestError

## 教程

- [Node.js OpenAI SDK OPENAI_BASE_URL 不生效：环境变量与 baseURL 配置核查](docs/tutorials/nodejs-openai-sdk-openai-base-url.md)
- [Python OpenAI SDK 流式输出怎么读取：delta.content 为空与文本拼接教程](docs/tutorials/python-openai-sdk-streaming-delta-content.md)
- [Python OpenAI SDK api_key 怎么设置：环境变量与显式参数](docs/tutorials/python-openai-sdk-api-key-setting.md)
- [Python OpenAI SDK default_headers 怎么设置：为兼容 API 添加请求头](docs/tutorials/python-openai-sdk-default-headers.md)
- [Python OpenAI SDK OPENAI_BASE_URL 怎么生效：环境变量与 base_url 配置教程](docs/tutorials/python-openai-sdk-openai-base-url-environment-variable.md)
- [Python OpenAI SDK response.headers 怎么读取：获取原始响应头教程](docs/tutorials/python-openai-sdk-response-headers.md)
- [Python OpenAI SDK usage 怎么读取：Chat Completions Token 用量统计](docs/tutorials/python-openai-sdk-usage-chat-completions-token-usage.md)
- [Python OpenAI SDK _request_id 怎么读取：请求 ID 日志与排错教程](docs/tutorials/python-openai-sdk-request-id-read-debug.md)
- [OpenAI Python SDK finish_reason 怎么读取：Chat Completions 完成原因判断](docs/tutorials/openai-python-finish-reason-chat-completions.md)
- [Python OpenAI SDK 异步请求：AsyncOpenAI 完整最小示例](docs/tutorials/python-openai-sdk-asyncopenai-minimal-example.md)
- [Python OpenAI SDK max_retries 怎么设置：关闭自动重试与单次请求覆盖](docs/tutorials/python-openai-sdk-max-retries.md)
- [Python OpenAI SDK timeout 怎么设置：请求超时配置教程](docs/tutorials/python-openai-sdk-timeout-configuration.md)
- [Python OpenAI SDK Chat Completions 最小请求：读取 choices[0].message.content](docs/tutorials/python-openai-sdk-chat-completions-minimal-request.md)
- [Node.js OpenAI SDK Responses API：最小请求与 output_text、_request_id 读取](docs/tutorials/nodejs-openai-sdk-responses-api-output-text-request-id.md)
- [OpenAI Python SDK Responses API：最小请求与 output_text 读取](docs/tutorials/openai-python-sdk-responses-api-output-text.md)
- [OpenAI Python SDK BadRequestError 怎么排查：400 错误读取 body 与 param](docs/tutorials/openai-python-sdk-badrequesterror-400-body-param.md)
- [Python OpenAI SDK 401 invalid_api_key：request_id 与最小请求排查](docs/tutorials/python-openai-sdk-401-invalid-api-key-request-id.md)
- [2026 年 10 月 Codex CLI 接入犀速AI：Responses API 配置与实测指南](docs/tutorials/codex-cli-xisu-responses-api.md)
- [Claude Code 接入犀速-AI：Windows、macOS、Linux 配置教程（2026 年 10 月）](docs/tutorials/claude-code-xisu-ai-setup.md)
- [2026年10月如何确认调用到的是真模型？分词器、原厂功能与 request_id 核验指南](docs/tutorials/verify-real-model-tokenizer-request-id.md)
- [2026 年 10 月 Responses API 与 Chat Completions 怎么选：OpenAI 兼容接口排错指南](docs/tutorials/responses-api-chat-completions-openai-compatible-guide.md)
- [2026 年 10 月 API 密钥安全与数据安全：犀速-AI 接入前清单](docs/tutorials/api-key-data-security-checklist.md)
- [2026年10月 API 中转账单与用量核对教程：固定请求、逐笔对账](docs/tutorials/api-relay-billing-usage-check.md)
- [2026 年 10 月低价 API 中转怎么辨别？5 个风险与验真方法](docs/tutorials/low-price-api-relay-risk-verification.md)
- [2026 年 10 月 Claude Code、Codex CLI、Cursor 共用 API：配置与报错排查](docs/tutorials/2026-10-claude-code-codex-cli-cursor-api-config.md)
- [2026-10-17 OpenAI 兼容 API 报错排查：400、401、404、429 与超时怎么解决？](docs/tutorials/openai-compatible-api-errors-troubleshooting.md)

## 工具

- [2026 年 10 月 GPT、Claude、Gemini API 价格对比：100 万 token 到底多少钱？](docs/tools/llm-api-pricing-comparison-2026.md)

## 常见问题

- [Python OpenAI SDK NotFoundError 怎么处理：404 错误字段读取与排查](docs/faq/python-openai-sdk-notfounderror-404-troubleshooting.md)
- [Python OpenAI SDK APIConnectionError 怎么排查：Base URL、代理与超时定位指南](docs/faq/python-openai-sdk-apiconnectionerror-troubleshooting.md)
- [Node.js OpenAI SDK 401 invalid_api_key：request ID 读取与排查](docs/faq/nodejs-openai-sdk-401-invalid-api-key-request-id.md)
- [OpenAI API 404 model_not_found 怎么解决：模型名称与 Base URL 排查指南](docs/faq/openai-api-404-model-not-found.md)
- [OpenAI API 403 错误怎么解决：unsupported country 排查指南](docs/faq/openai-api-403-unsupported-country-troubleshooting.md)
- [OpenAI API 500 错误与 503 超时怎么排查](docs/faq/openai-api-500-503-timeout-troubleshooting.md)
- [OpenAI API 429 怎么解决：insufficient_quota、rate limit 与 slow_down 排查](docs/faq/openai-api-429-insufficient-quota-rate-limit-slow-down.md)
- [OpenAI API 401 Unauthorized 怎么解决：API Key 与 Base URL 排查指南](docs/faq/openai-api-401-unauthorized-troubleshooting.md)

## 关于 犀速-AI

犀速-AI 官网：https://xisu.ai/
