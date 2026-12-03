# bioinfo-starter

生物信息学入门的地图 + 现成流程清单。写给刚被导师说"做生信"、但不知道该从哪儿下手的人。

## 这里有什么

### docs/ —— 三份导论

| 文档 | 内容 |
|---|---|
| `01-生信是什么-全景导论.md` | 三层本质（生物/数据/计算）、中心法则主干、数据流骨架、技术栈、学习路径、择业现实 |
| `02-方向地图-12个主流方向与黄金工具链.md` | 12 个方向各自：问什么、数据长什么样、几步走、用什么工具、出什么图 |
| `03-工作流全景-nfcore-snakemake-galaxy与选型.md` | 五大引擎对比、选型决策树、装工作流的真实磁盘代价与分层策略 |

### pipelines/ —— 可直接用的清单与命令

| 文件 | 内容 |
|---|---|
| `nf-core-pipelines-162条.csv` | nf-core 全量 162 条（版本、stars、更新时间、描述） |
| `nf-core-按方向分类-162条.md` | 同上，按 9 个方向分类的可读版 |
| `snakemake-catalog-483.csv` | Snakemake 官方目录 483 条 |
| `01-rnaseq-入门命令.md` | 一条 RNA-seq 从 FASTQ 到差异基因表的完整命令 |
| `02-网络药理学-复方靶点分析流程.md` | 中药网络药理学 6 步流程，含真实 R/Python 代码与 8 个常见坑 |

## 三个最该先知道的结论

**① 生信不是"一个方向"**，是 12 个方向的集合。听到"做生信"要追问：具体哪个方向、什么数据、什么产出。

**② 工作流的价值可以分层买**。只要 DAG + 断点续跑，30 行 Snakefile 加 conda 就够（约 8 GB）。容器化是为"跨机器可复现"付的税，个人单机可以晚点付（+8~15 GB/流程）。

**③ 别一上来跑 STAR**。建人类索引要 30 GB 内存。16 GB 的机器用 HISAT2 或 Salmon。

## 免费 API（查文献用，比搜索引擎准）

```
Europe PMC  https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=...&format=json&resultType=core
Crossref    https://api.crossref.org/works?query.bibliographic=...&rows=20
ChEMBL      https://www.ebi.ac.uk/chembl/api/data/activity.json?assay_type=B
```

`resultType=core` 才能拿到完整摘要——判断一篇文章做了什么，必须看摘要，不能只看标题。

## 许可

文档与清单：CC BY 4.0。数据来自 nf-core / Snakemake 官方目录，遵循其原始许可。