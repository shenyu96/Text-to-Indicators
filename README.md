# Text-to-Indicators · 经济指标自主选择

**Beyond Text-to-SQL：先理解业务，再查询数据。**

[架构设计](ARCHITECTURE.md) · [使用案例](examples/consumer-analysis.md) · [评测说明](benchmark/README.md)

## 为什么做这个项目？

智能问数不只有 SQL 生成问题。对于拥有大量预定义指标的经济分析系统，真正影响结果质量的是：模型是否能够理解业务需求、选择必要且充分的指标，并保持统计口径一致。

本方案源于作者在经济分析项目中对数据库模糊查询、知识库、向量检索及知识图谱等路线的实践探索。最终形成了一套基于 Skill 的分层业务知识组织与自主指标选择方法，这套方法已在多个项目中复用。

## 核心设计

- 主 Skill 负责业务分类、边界与选择原则，参考文件存放各领域指标名称和标识。
- 模型根据任务按需加载参考文件，自主选择核心指标与必要关联指标，支持跨领域组合与补查。
- 统一数据工具通过参数化方式查询真实数据，模型不负责生成 SQL。
- 核心机制不强制依赖向量数据库、Embedding 模型或知识图谱。

```mermaid
flowchart TD
    A[用户问题] --> B[理解业务需求与领域导航]
    B --> C[按需加载分类参考文件]
    C --> D[自主选择核心及关联指标]
    D --> E[统一参数化查询]
    E --> F{证据是否充分}
    F -->|不足| C
    F -->|充分| G[回答或分析]
```

## 快速体验

示例查询工具仅依赖 Python 3.10+ 标准库，内置数据为虚构数据。

```bash
python demo/query_indicators.py --codes RETAIL_SALES AUTO_RETAIL --region demo-city --start 2026-08 --end 2026-08
```

该命令展示确定性数据查询，不调用模型，也不代表完成了指标选择评测。

正式版本中，将 `skills/economic-indicator-selection/` 放入宿主 Agent 支持的 Skill 目录，并按照 [工具接入约定](docs/data-tool-contract.md) 接入自己的指标数据。具体安装方式以宿主文档及实测为准。

## 适用边界

适合经济监测、经营分析、产业分析、指标型数据查询与报告任务。不主张取代通用 Text-to-SQL、任意多表分析或所有 RAG 场景。

