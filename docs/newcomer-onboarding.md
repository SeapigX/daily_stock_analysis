# 新人入门：daily_stock_analysis 代码库导览

> 目标：帮你在 1~2 天内建立对项目的整体认知，知道“从哪里看、先看什么、如何动手改”。

## 1. 项目是做什么的？

`daily_stock_analysis` 是一个围绕“股票分析 + 多渠道推送”的全链路系统，核心能力包括：

- 拉取多市场股票数据（A/H/US）。
- 结合技术面、新闻检索与 LLM 生成分析结论。
- 通过 CLI、Web API、Bot 等入口触发任务。
- 将分析结果推送到企业微信、飞书、Telegram、邮件等渠道。

从执行链路看，最核心的一条路径是：

1. 读取配置与参数。
2. 获取股票数据并落库。
3. 组装分析上下文并调用 AI。
4. 生成报告并通知发送。

---

## 2. 先看这 10 个关键文件

按阅读优先级建议如下（建议顺序）：

1. `README.md`：产品能力、运行方式、配置全景。
2. `main.py`：CLI 入口、调度模式、运行参数。
3. `src/core/pipeline.py`：核心分析流水线（最重要）。
4. `src/config.py`：环境变量和配置对象来源。
5. `data_provider/`：数据源适配层（AkShare/YFinance/Tushare 等）。
6. `src/analyzer.py`：LLM 分析器与输出结构。
7. `src/search_service.py`：新闻与情报检索聚合。
8. `src/notification.py` + `src/notification_sender/`：推送编排与渠道发送。
9. `api/app.py` + `api/v1/`：FastAPI 服务入口与 API 路由。
10. `tests/`：回归测试样例，帮助理解预期行为。

---

## 3. 仓库整体结构（按职责分层）

```text
.
├── main.py                    # CLI 主入口，调度分析/定时/Web/API 等模式
├── api/                       # FastAPI 后端（路由、中间件、schemas）
├── apps/dsa-web/              # 前端 Web UI（Vite + TS）
├── bot/                       # Bot 接入层（命令分发、平台适配）
├── data_provider/             # 行情与实时数据源抽象/适配
├── src/
│   ├── core/                  # 核心编排：pipeline、market_review、trading_calendar
│   ├── services/              # 业务服务层（system config / backtest / history ...）
│   ├── repositories/          # 数据访问层
│   ├── agent/                 # Agent 策略与执行框架
│   ├── notification_sender/   # 各渠道发送实现
│   └── *.py                   # config、analyzer、scheduler 等通用模块
├── strategies/                # Agent 策略 YAML（内置策略）
├── docs/                      # 使用与部署文档
└── tests/                     # 单元/集成测试
```

---

## 4. 核心类图（PlantUML）

> 这不是 1:1 的完整源码图，而是便于新人理解的“关键抽象图”。

```plantuml
@startuml
skinparam classAttributeIconSize 0

class StockAnalysisPipeline {
  +fetch_and_save_stock_data(code)
  +analyze_stock(code, report_type, query_id)
  +run_batch(codes)
}

class Config
class DataFetcherManager {
  +get_daily_data(code, days)
  +get_realtime_quote(code)
  +get_chip_distribution(code)
  +get_stock_name(code)
}

class GeminiAnalyzer {
  +analyze_stock(context)
}

class SearchService {
  +search_comprehensive_intel(stock_code, stock_name)
}

class StockTrendAnalyzer {
  +analyze(df, code)
}

class NotificationService {
  +notify(results)
}

class Database {
  +save_stock_data(...)
  +get_analysis_context(...)
  +save_analysis_result(...)
}

StockAnalysisPipeline --> Config
StockAnalysisPipeline --> DataFetcherManager
StockAnalysisPipeline --> GeminiAnalyzer
StockAnalysisPipeline --> SearchService
StockAnalysisPipeline --> StockTrendAnalyzer
StockAnalysisPipeline --> NotificationService
StockAnalysisPipeline --> Database
@enduml
```

---

## 5. 主流程图（PlantUML）

```plantuml
@startuml
start
:Load .env and runtime args;
:Build Config and StockAnalysisPipeline;

if (Dry run?) then (yes)
  :Fetch market data only;
  stop
else (no)
endif

:Loop each stock code;
:Fetch & save daily data;
if (Fetch success?) then (yes)
  :Get realtime quote/chip data;
  :Run trend analysis;
  :Run search intelligence;
  :Load analysis context from DB;
  :Call LLM analyzer;
  :Persist analysis result;
else (no)
  :Record error and continue;
endif

:Build summary report;
:Send notifications (multi-channel);
stop
@enduml
```

---

## 6. 新人必须理解的“重要内容”

### 6.1 配置优先级与运行模式

- 统一通过 `.env` 与 `src/config.py` 管理配置。
- 入口参数（如 `main.py --stocks`）会覆盖部分默认配置。
- 常见运行模式：
  - `python main.py`：标准分析流程。
  - `python main.py --schedule`：定时模式。
  - `python main.py --serve-only`：仅 API/Web 服务。

### 6.2 Pipeline 是业务中枢

`StockAnalysisPipeline` 统一编排了：

- 数据获取（`DataFetcherManager`）。
- 趋势分析（`StockTrendAnalyzer`）。
- 搜索增强（`SearchService`）。
- LLM 分析（`GeminiAnalyzer` / Agent 模式）。
- 结果持久化与通知推送。

你改任何“分析行为”，大概率都要回到 `src/core/pipeline.py` 看影响链路。

### 6.3 数据源是“可替换适配层”

`data_provider/` 下每个 fetcher 都实现统一能力接口。核心价值是：

- 同一能力多源兜底。
- 支持按市场/品类切换最优源。
- 上层业务不需要关心每个三方 SDK 的细节。

### 6.4 API 与前端是分层解耦的

- `api/` 提供统一后端服务。
- `apps/dsa-web/` 是独立前端工程。
- `api/app.py` 负责在生产模式下托管前端静态资源，并做 SPA fallback。

### 6.5 测试目录是“行为说明书”

遇到不熟悉逻辑，先看对应 `tests/test_xxx.py`：

- 能快速知道模块边界。
- 能判断修改是否破坏既有行为。
- 能帮助你写最小回归用例。

---

## 7. 推荐学习路径（7 天版）

### Day 1：跑通全流程

- 按 `README.md` 完成 `.env` 配置。
- 本地运行一次 `python main.py --dry-run`。
- 再运行一次标准模式，观察日志和输出。

### Day 2：读主干代码

- 重点读 `main.py` + `src/core/pipeline.py`。
- 画出你自己的“函数调用路径图”（哪怕是手绘）。

### Day 3：读配置与数据层

- 通读 `src/config.py`。
- 选一个数据源（例如 `yfinance_fetcher.py`）读到底。

### Day 4：读 AI 分析与报告生成

- 看 `src/analyzer.py`、`src/formatters.py`、`src/stock_analyzer.py`。
- 关注输入上下文结构与输出字段约定。

### Day 5：读 API/Web 入口

- 看 `api/app.py` 与 `api/v1/` 路由。
- 若改前端，再看 `apps/dsa-web/src` 的请求层和页面状态流。

### Day 6：做一个小改动并写测试

- 推荐从 docs 或 config 默认值这类低风险改动开始。
- 同步补一条对应测试（或至少语法检查 + 手工验证步骤）。

### Day 7：总结和复盘

- 写一份“模块地图 + 改动风险点”笔记。
- 整理一份你自己的 Debug checklist（数据源、配置、网络、推送渠道）。

---

## 8. 开发建议（避免踩坑）

- 先改最小闭环，再考虑重构；避免一次性跨层大改。
- 修改配置项时，务必同步 `.env.example` 与文档。
- 关注日志可观测性：异常信息要带上下文（股票代码、数据源、阶段）。
- 对外部依赖（搜索/行情/LLM）要有降级意识，避免单点失败中断全流程。
- 提交前至少做语法检查或目标测试，确保回归可控。

---

## 9. 给新同学的第一条任务建议

从下面三类里选一条开始最稳妥：

1. **docs 类**：补齐某个配置项文档与 FAQ。
2. **test 类**：为已有 bugfix 增加缺失测试。
3. **small fix 类**：改一处错误提示文案并补日志上下文。

这样可以最快熟悉仓库，又不会在首周引入高风险改动。
