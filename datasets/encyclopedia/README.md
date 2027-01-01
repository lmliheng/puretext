# 净语 PureText · 百科领域

> 人工逐条审查、提纯沉淀的高质量百科文本子数据集。最近更新：2027-01-01T14:42:33.311Z

- 样本总数：**2762**
- Parquet 文件：`encyclopedia.parquet`（列：text、domain、source、source_path、source_row、note、added_at、hash）
- 导出格式：JSON Lines（按来源保留原始字段）+ Parquet（按领域汇总）
- 来源元数据见本目录 `manifest.json`（来源、行号、源文件、sha256）

## 来源汇总

| ModelScope 数据集 | 审查通过样本 | 导出文件 |
| --- | ---: | --- |
| [manual/pasted](https://modelscope.cn/datasets/manual/pasted) | 2762 | `manual__pasted/encyclopedia.jsonl` (2762 条) |

## 说明

- 本目录是净语 PureText 的一个领域子数据集，与其他领域分开维护。
- 总览与领域分布见 [上级 README](../../README.md) 与 [总 manifest](../../manifest.json)。
- 未修改原始字段；数据集许可证请以各自 ModelScope 页面为准。
