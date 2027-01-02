---
license: other
license_name: mixed-public-domain-and-reviewed
task_categories:
- text-generation
language:
- zh
pretty_name: 净语 PureText
size_categories:
- 1K<n<10K
tags:
- chinese
- pretraining-corpus
configs:
- config_name: default
  data_files:
  - split: train
    path: datasets/*/*.parquet
---
# 净语 PureText · 高质量文本语料

> 人工逐条审查、提纯沉淀的高质量文本数据集。最近更新：2027-01-02T06:46:12.656Z

- 样本总数：**76728**
- 组织方式：按领域划分为多个子数据集，存放在 `datasets/<领域>/`，每个子数据集有独立的 `README.md`、`manifest.json` 与分片 Parquet（`train-00000.parquet`、`train-00001.parquet`…，每次提交追加新分片，旧分片不改动）
- 导出格式：JSON Lines（每行保留源数据原始字段）+ 按领域分片的 Parquet（列：text、domain、source、source_path、source_row、note、added_at、hash）
- 来源元数据见总 `manifest.json` 与各领域子 `manifest.json`（领域、行号、源文件、sha256）

## 领域分布（子数据集）

| 领域（子数据集） | 目录 | 样本数 | 来源数据集 |
| --- | --- | ---: | --- |
| [学术论文](datasets/academic/README.md) | `datasets/academic/` | 3087 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [农业](datasets/agriculture/README.md) | `datasets/agriculture/` | 904 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [人工智能](datasets/ai/README.md) | `datasets/ai/` | 440 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [生物](datasets/biology/README.md) | `datasets/biology/` | 1772 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [代码](datasets/code/README.md) | `datasets/code/` | 688 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [教育](datasets/education/README.md) | `datasets/education/` | 16896 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [百科](datasets/encyclopedia/README.md) | `datasets/encyclopedia/` | 2842 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [财经](datasets/finance/README.md) | `datasets/finance/` | 2483 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [通用](datasets/general/README.md) | `datasets/general/` | 10564 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [硬件](datasets/hardware/README.md) | `datasets/hardware/` | 701 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [法律](datasets/law/README.md) | `datasets/law/` | 3196 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [文学](datasets/literature/README.md) | `datasets/literature/` | 471 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [数学](datasets/math/README.md) | `datasets/math/` | 935 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [医学](datasets/medicine/README.md) | `datasets/medicine/` | 31585 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [新闻](datasets/news/README.md) | `datasets/news/` | 162 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |
| [其他](datasets/other/README.md) | `datasets/other/` | 2 | [manual/pasted](https://modelscope.cn/datasets/manual/pasted) |

## 说明

- 样本经人工审查：剔除模板/导航/广告/低信息密度/重复/乱码内容后保留，并按领域归入对应子数据集。
- 未修改原始字段；如需清洗版字段请在导出后另行处理。
- 数据集许可证请以各自 ModelScope 页面为准。
