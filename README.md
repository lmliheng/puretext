# 净语 PureText · 高质量文本语料

> 人工逐条审查、提纯沉淀的高质量文本数据集。最近更新：2026-12-28T08:31:57.139Z

- 样本总数：**8**
- 组织方式：按领域划分为多个子数据集，存放在 `datasets/<领域>/`，每个子数据集有独立的 `README.md`、`manifest.json` 与 `<领域>.parquet`
- 导出格式：JSON Lines（每行保留源数据原始字段）+ 按领域汇总的 Parquet（列：text、domain、source、source_path、source_row、note、added_at、hash）
- 来源元数据见总 `manifest.json` 与各领域子 `manifest.json`（领域、行号、源文件、sha256）

## 领域分布（子数据集）

| 领域（子数据集） | 目录 | 样本数 | 来源数据集 |
| --- | --- | ---: | --- |
| [教育](datasets/education/README.md) | `datasets/education/` | 4 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [法律](datasets/law/README.md) | `datasets/law/` | 3 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [新闻](datasets/news/README.md) | `datasets/news/` | 1 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |

## 说明

- 样本经人工审查：剔除模板/导航/广告/低信息密度/重复/乱码内容后保留，并按领域归入对应子数据集。
- 未修改原始字段；如需清洗版字段请在导出后另行处理。
- 数据集许可证请以各自 ModelScope 页面为准。
