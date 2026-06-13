# My First Agents

这是一个用于学习 Agent 基础实现的小项目，主要包含两种智能体模式：

- ReAct Agent：让模型按照 `Thought -> Action -> Observation` 的循环思考、调用工具并最终回答。
- Plan-and-Solve Agent：先让模型生成解决计划，再逐步执行计划得到最终答案。

项目使用 OpenAI 兼容接口调用大语言模型，并使用 SerpApi 作为网页搜索工具。

## 项目结构

```text
my-first-agents/
├── llm.py                  # OpenAI 兼容的大语言模型客户端
├── tools.py                # 外部工具，目前包含 SerpApi 搜索工具
├── tool_excutor.py         # 工具注册与执行器
├── ReAct_agent.py          # ReAct Agent 实现
├── Plan_and_Solve_agent.py # Plan-and-Solve Agent 实现
├── .env                   # 本地环境变量，不提交到 Git
└── .gitignore             # Git 忽略规则
```

## 环境准备

推荐使用已经创建好的 Conda 环境：

```powershell
conda activate hello-agent
```

如果需要手动安装依赖：

```powershell
pip install openai python-dotenv google-search-results
```

## 环境变量

在项目根目录创建 `.env` 文件：

```env
LLM_API_KEY="YOUR-API-KEY"
LLM_MODEL_ID="YOUR-MODEL"
LLM_BASE_URL="YOUR-URL"
SERPAPI_API_KEY="YOUR-SERPAPI-KEY"
```

`.env` 已加入 `.gitignore`，不要把真实密钥提交到仓库。

## 运行示例

运行工具执行器，测试搜索工具：

```powershell
python tool_excutor.py
```

运行 ReAct Agent：

```powershell
python ReAct_agent.py
```

运行 Plan-and-Solve Agent：

```powershell
python Plan_and_Solve_agent.py
```

也可以显式使用 Conda 环境里的解释器：

```powershell
D:\Program\anaconda\envs\hello-agent\python.exe ReAct_agent.py
```

## 核心思路

### LLM 客户端

`llm.py` 中的 `HelloAgentsLLM` 负责读取 `.env` 配置，并通过 OpenAI 兼容接口调用模型。它默认使用流式输出，因此可以实时看到模型生成内容。

### 工具系统

`tool_excutor.py` 中的 `ToolExecutor` 负责：

- 注册工具
- 展示可用工具
- 根据工具名获取对应函数

`tools.py` 中当前实现了一个 `Search` 工具，用于调用 SerpApi 搜索网页信息。

### ReAct Agent

`ReAct_agent.py` 的运行流程是：

1. 把用户问题、可用工具和历史记录拼成提示词。
2. 让模型输出 `Thought` 和 `Action`。
3. 如果 `Action` 是 `Search[...]`，就调用搜索工具。
4. 把工具返回结果作为 `Observation` 写入历史。
5. 重复以上过程，直到模型输出 `Finish[...]`。

### Plan-and-Solve Agent

`Plan_and_Solve_agent.py` 的运行流程是：

1. `Planner` 先把复杂问题拆成多个步骤。
2. `Executor` 按计划逐步执行每个步骤。
3. 最后一步的结果作为最终答案。

## 注意事项

- 如果模型输出格式不符合预期，正则解析可能失败。
- 如果搜索失败，请检查 `SERPAPI_API_KEY` 是否配置正确。
- 如果模型调用失败，请检查 `LLM_API_KEY`、`LLM_MODEL_ID` 和 `LLM_BASE_URL`。
