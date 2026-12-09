# 原生 Tool Calling 速查

> 对应：第 2 周 · `phase1-foundations/week02-native-tools/`
> 状态：骨架，学习过程中填充

## 核心概念

- 工具定义：`name` + `description` + `input_schema`（JSON Schema）
- 模型返回 `tool_use`（工具名 + 参数 JSON），而不是直接执行
- 执行工具后，把结果作为 `tool_result` 回传给模型，进入下一轮
- 完整循环：模型请求工具 → 应用执行 → 回传结果 → 模型继续（直到无工具调用）

## Anthropic Messages API

- 请求参数：`tools=[{name, description, input_schema}]`
- 响应 `stop_reason == "tool_use"` 时需处理工具调用
- `tool_result` 需带 `tool_use_id` 与调用一一对应

## 要点

- 工具描述决定模型选不选它 —— 描述要写清楚用途和边界
- 参数校验一定要做（schema 只是提示，模型可能给错）
- 处理异常：工具报错也应以 `tool_result`（is_error）回传而非直接崩溃

## 踩坑记录

- （待补充）
