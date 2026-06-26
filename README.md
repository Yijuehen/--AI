# TradingAgents

基于多智能体LLM的金融交易分析框架，通过分析师团队协作生成投资决策。

## 项目结构

```
交易AI/
├── tradingagents/          # 核心模块
│   ├── agents/             # 智能体模块
│   │   ├── analysts/       # 分析师团队
│   │   │   ├── market_analyst.py       # 市场分析师
│   │   │   ├── sentiment_analyst.py    # 情绪分析师
│   │   │   ├── news_analyst.py         # 新闻分析师
│   │   │   └── fundamentals_analyst.py # 基本面分析师
│   │   ├── researchers/    # 研究员团队
│   │   │   ├── bull_researcher.py      # 多头研究员
│   │   │   └── bear_researcher.py      # 空头研究员
│   │   ├── managers/       # 管理团队
│   │   │   ├── research_manager.py     # 研究经理
│   │   │   └── portfolio_manager.py    # 投资组合经理
│   │   ├── risk_mgmt/      # 风险管理团队
│   │   │   ├── aggressive_debator.py   # 激进分析师
│   │   │   ├── conservative_debator.py # 保守分析师
│   │   │   └── neutral_debator.py      # 中性分析师
│   │   ├── trader/         # 交易员
│   │   │   └── trader.py
│   │   └── utils/          # 工具模块
│   ├── dataflows/          # 数据获取模块
│   │   ├── y_finance.py               # Yahoo Finance数据源
│   │   ├── alpha_vantage.py           # Alpha Vantage数据源
│   │   ├── reddit.py                  # Reddit数据
│   │   └── stocktwits.py              # StockTwits数据
│   ├── graph/              # LangGraph工作流配置
│   │   ├── trading_graph.py           # 主图配置
│   │   ├── setup.py                   # 图节点设置
│   │   ├── conditional_logic.py       # 条件逻辑
│   │   ├── propagation.py             # 状态传播
│   │   └── reflection.py              # 反思机制
│   ├── llm_clients/        # LLM客户端
│   │   ├── openai_client.py           # OpenAI客户端
│   │   ├── google_client.py           # Google客户端
│   │   ├── anthropic_client.py        # Anthropic客户端
│   │   ├── azure_client.py            # Azure客户端
│   │   └── factory.py                 # 客户端工厂
│   ├── reports/            # 示例报告输出目录
│   └── default_config.py   # 默认配置
├── cli/                    # 命令行界面
├── tests/                  # 测试用例
├── learn/                  # 学习文档
├── assets/                 # 资源文件（截图等）
├── main.py                 # 编程接口入口
├── pyproject.toml          # 项目配置
├── requirements.txt        # 依赖列表
├── Dockerfile              # Docker镜像配置
├── docker-compose.yml      # Docker Compose配置
└── .env.example            # 环境变量示例
```

## 运行流程

TradingAgents采用五阶段协作流程生成投资决策：

```mermaid
flowchart TD
    subgraph I_分析师团队["I. 分析师团队"]
        MA[市场分析师] --> SA[情绪分析师] --> NA[新闻分析师] --> FA[基本面分析师]
    end
    
    subgraph II_研究团队["II. 研究团队"]
        BR[多头研究员] <--> BE[空头研究员] --> RM[研究经理]
    end
    
    subgraph III_交易团队["III. 交易团队"]
        TR[交易员]
    end
    
    subgraph IV_风险管理["IV. 风险管理团队"]
        AG[激进分析师] <--> CO[保守分析师] <--> NE[中性分析师]
    end
    
    subgraph V_投资组合["V. 投资组合管理"]
        PM[投资组合经理]
    end
    
    FA --> BR
    RM --> TR
    TR --> AG
    NE --> PM
```

### 各阶段职责

| 阶段 | 智能体 | 职责 |
|------|--------|------|
| I. 分析师团队 | 市场分析师 | 技术分析、价格走势、交易量 |
| | 情绪分析师 | 社交媒体情绪、市场 sentiment |
| | 新闻分析师 | 最新新闻、宏观事件、公司公告 |
| | 基本面分析师 | 财务报表、估值指标、业绩数据 |
| II. 研究团队 | 多头研究员 | 支持买入的论点 |
| | 空头研究员 | 支持卖出的论点 |
| | 研究经理 | 综合多空观点，制定投资计划 |
| III. 交易团队 | 交易员 | 制定具体交易执行计划 |
| IV. 风险管理团队 | 激进分析师 | 高风险高回报策略 |
| | 保守分析师 | 低风险稳健策略 |
| | 中性分析师 | 平衡风险收益策略 |
| V. 投资组合管理 | 投资组合经理 | 最终决策、风险评估、仓位建议 |

## 运行步骤

### 环境要求

- Python >= 3.10
- Conda 虚拟环境（推荐）

### 安装依赖

```bash
# 创建并激活虚拟环境（推荐）
conda create -n tradingagents python=3.10
conda activate tradingagents

# 安装依赖
pip install -r requirements.txt

# 或使用 uv（如果已安装）
uv sync
```

### 配置环境变量

复制 `.env.example` 为 `.env` 并配置API密钥：

```bash
cp .env.example .env
```

编辑 `.env` 文件，设置至少一个LLM提供商的API密钥：

```env
# OpenAI（推荐）
OPENAI_API_KEY=your-openai-api-key

# 或 Google Gemini
GOOGLE_API_KEY=your-google-api-key

# 或 Anthropic Claude
ANTHROPIC_API_KEY=your-anthropic-api-key
```

### 运行方式

#### 方式一：命令行界面（推荐）

```bash
# 安装为命令行工具
pip install -e .

# 运行CLI
tradingagents
```

CLI会引导您完成以下步骤：
1. 输入股票代码（如 SPY, NVDA, 0700.HK）
2. 选择分析日期
3. 选择输出语言
4. 选择分析师团队
5. 选择研究深度
6. 选择LLM提供商和模型

#### 方式二：编程接口

使用 `main.py` 或编写自定义脚本：

```python
from tradingagents.graph.trading_graph import TradingAgentsGraph
from tradingagents.default_config import DEFAULT_CONFIG

config = DEFAULT_CONFIG.copy()

# 自定义配置（可选）
config["llm_provider"] = "openai"
config["deep_think_llm"] = "gpt-5.5"
config["quick_think_llm"] = "gpt-5.4-mini"

# 初始化框架
ta = TradingAgentsGraph(debug=True, config=config)

# 运行分析
_, decision = ta.propagate("NVDA", "2024-05-10")
print(decision)
```

#### 方式三：Docker

使用Docker运行：

```bash
# 构建镜像
docker build -t tradingagents .

# 运行容器（需提前配置 .env 文件）
docker run -it --rm --env-file .env tradingagents

# 或使用 Docker Compose
docker-compose up
```

### 输出报告

分析完成后，报告将保存到默认路径 `~/.tradingagents/logs/{TICKER}/{DATE}/reports/`，结构如下：

```
~/.tradingagents/logs/{TICKER}/{DATE}/
├── reports/              # 分析报告
│   ├── market_report.md  # 市场分析
│   ├── sentiment_report.md # 情绪分析
│   ├── news_report.md    # 新闻分析
│   ├── fundamentals_report.md # 基本面分析
│   ├── investment_plan.md # 研究团队决策
│   ├── trader_investment_plan.md # 交易计划
│   └── final_trade_decision.md # 最终决策
└── message_tool.log      # 消息和工具调用日志
```

## 支持的数据源

| 数据类型 | 支持的提供商 |
|----------|-------------|
| 股票价格 | yfinance, Alpha Vantage |
| 技术指标 | yfinance, Alpha Vantage |
| 基本面数据 | yfinance, Alpha Vantage |
| 新闻 | yfinance, Alpha Vantage |
| 社交媒体 | Reddit, StockTwits |

## 支持的LLM提供商

- OpenAI (GPT-4, GPT-5系列)
- Google Gemini
- Anthropic Claude
- Azure OpenAI
- Ollama (本地部署)
- DeepSeek
- Qwen (阿里云)
- GLM (智谱)
- MiniMax

## 配置说明

主要配置项（可通过环境变量或 `default_config.py` 修改）：

| 环境变量 | 说明 | 默认值 |
|----------|------|--------|
| `TRADINGAGENTS_LLM_PROVIDER` | LLM提供商 | openai |
| `TRADINGAGENTS_DEEP_THINK_LLM` | 深度思考模型 | gpt-5.5 |
| `TRADINGAGENTS_QUICK_THINK_LLM` | 快速思考模型 | gpt-5.4-mini |
| `TRADINGAGENTS_OUTPUT_LANGUAGE` | 输出语言 | English |
| `TRADINGAGENTS_MAX_DEBATE_ROUNDS` | 研究辩论轮数 | 1 |
| `TRADINGAGENTS_MAX_RISK_ROUNDS` | 风险辩论轮数 | 1 |
| `TRADINGAGENTS_CHECKPOINT_ENABLED` | 启用检查点 | false |
| `TRADINGAGENTS_RESULTS_DIR` | 报告输出目录 | ~/.tradingagents/logs |

## 测试

运行测试套件：

```bash
# 运行所有测试
pytest

# 仅运行单元测试
pytest -m unit

# 仅运行冒烟测试
pytest -m smoke
```

## 许可证

MIT License

## 致谢

本项目基于 LangChain 和 LangGraph 框架构建，数据源来自 Yahoo Finance 和 Alpha Vantage。