# 净语 PureText · 文学领域

> 人工逐条审查、提纯沉淀的高质量文学文本子数据集。最近更新：2026-12-28T11:45:52.390Z

- 样本总数：**1868**
- Parquet 文件：`literature.parquet`（列：text、domain、source、source_path、source_row、note、added_at、hash）
- 导出格式：JSON Lines（按来源保留原始字段）+ Parquet（按领域汇总）
- 来源元数据见本目录 `manifest.json`（来源、行号、源文件、sha256）

## 来源汇总

| ModelScope 数据集 | 审查通过样本 | 导出文件 |
| --- | ---: | --- |
| [manual/pasted](https://modelscope.cn/datasets/manual/pasted) | 1868 | `manual__pasted/literature.jsonl` (1868 条) |

## 说明

- 本目录是净语 PureText 的一个领域子数据集，与其他领域分开维护。
- 总览与领域分布见 [上级 README](../../README.md) 与 [总 manifest](../../manifest.json)。
- 未修改原始字段；数据集许可证请以各自 ModelScope 页面为准。
