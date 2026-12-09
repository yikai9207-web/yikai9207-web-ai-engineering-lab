# Python 异步与 Pydantic 速查

> 对应：第 1 周 · `phase1-foundations/week01-async-fastapi/`
> 状态：骨架，学习过程中填充

## asyncio

- `asyncio.run(main())` —— 入口，创建并管理事件循环
- `await` 只能出现在 `async def` 内部
- `asyncio.gather(*coros)` —— 并发运行多个协程，收集结果
- `asyncio.TaskGroup`（3.11+）—— 结构化并发，子任务异常统一处理
- `asyncio.sleep` —— 非阻塞等待；不要用 `time.sleep`
- 同步阻塞代码用 `asyncio.to_thread(fn, ...)` 丢进线程池

## Pydantic v2

- `BaseModel`：字段校验与类型转换
- `Field(...)`：默认值、约束（`min_length`、`ge` 等）、描述
- `model_validate(obj)` / `model_dump()` —— v1 的 `parse_obj` / `dict` 已改名
- `model_json_schema()` —— 生成 JSON Schema（工具调用会用到）

## FastAPI

- 路由：`@app.get("/path")`，async 处理函数
- 请求体：Pydantic 模型自动校验 + 文档生成
- `Depends()` —— 依赖注入（数据库、配置、鉴权）
- 自动文档：`/docs`（Swagger UI）、`/redoc`

## 踩坑记录

- （待补充）
