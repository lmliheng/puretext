# 净语 PureText · 教育领域

> 人工逐条审查、提纯沉淀的高质量教育文本子数据集。最近更新：2027-01-02T06:46:12.656Z

- 样本总数：**16896**
- Parquet 分片（3 个）：`train-00000.parquet`、`train-00001.parquet`、`train-00002.parquet`（列：text、domain、source、source_path、source_row、note、added_at、hash）
- 导出格式：JSON Lines（按来源保留原始字段）+ Parquet 分片（每次提交追加新分片 train-0000N.parquet，已有分片不改动）
- 来源元数据见本目录 `manifest.json`（来源、行号、源文件、sha256）

## 来源汇总

| ModelScope 数据集 | 审查通过样本 | 导出文件 |
| --- | ---: | --- |
| [manual/pasted](https://modelscope.cn/datasets/manual/pasted) | 16896 | `manual__pasted/education.jsonl` (16896 条) |

## 说明

- 本目录是净语 PureText 的一个领域子数据集，与其他领域分开维护。
- 总览与领域分布见 [上级 README](../../README.md) 与 [总 manifest](../../manifest.json)。
- 未修改原始字段；数据集许可证请以各自 ModelScope 页面为准。
