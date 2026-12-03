# 03 · 生信工作流全景（有没有现成的？有，而且极多）

> 抓取日期 2026-12-01。数据源：nf-co.re 官方 API、Snakemake 官方目录、Galaxy 培训网。
> 本目录下配套文件：
> - `nf-core-按方向分类-162条.md`（全量分类清单）
> - `nf-core-pipelines-162.csv`（全量原始数据）
> - `snakemake-catalog-483.csv`（Snakemake 官方目录全量）

---

## 一、先明确：生信"工作流"到底指什么

不是"一份操作手册"，而是**可执行的代码**。一个合格的工作流包含五层：

```
1. 流程定义   步骤 + 依赖关系（DAG）：能不能并行、谁先谁后
2. 环境隔离   每一步跑在哪个容器/conda 环境里（版本锁定）
3. 资源声明   每步要几核、多少内存、多长时间
4. 调度执行   本机 / SLURM / 云批量，失败自动重试，断点续跑
5. 产出归档   报告（MultiQC）、软件版本清单、运行日志、参数快照
```

**手工敲命令的问题**：换台机器版本就变、跑到第 8 步崩了要重来、20 个样本要开 20 个窗口、三个月后自己都复现不了。工作流就是解决这四件事。

---

## 二、五大引擎对比（选型看这张表）

| 引擎 | 语言/形态 | 生态规模 | 优势 | 劣势 | 谁在用 |
|---|---|---|---|---|---|
| **Nextflow + nf-core** | Groovy DSL2 | **162** 条官方最佳实践流程（nf-core） | 容器原生、云/HPC 无缝、社区最大、临床级可复现、`-resume` 断点续跑极强 | 需要学 Groovy；抽象较重 | 欧洲生物信息所 EMBL-EBI、临床诊断、测序公司 |
| **Snakemake** | Python | **483** 条（官方目录，含非生物领域） | 直接写 Python、灵活、上手快、单机/HPC 都好用 | 云支持弱于 Nextflow；生态质量参差（很多个人项目） | 欧美多数实验室、表观、生态学 |
| **WDL + Cromwell** | WDL | GATK 官方流程 | Broad 出品、GATK 生态、Terra 平台（云端点几下就跑） | 社区偏窄、语法旧（1.0 后改善） | 基因组学/临床、Terra 用户 |
| **Galaxy** | 图形界面 | 数千个工具、数千条公开 workflow | **零代码**、教学神器、湿实验人员友好、可分享链接 | 大规模数据效率低、定制难 | 教学、非计算背景科研人员 |
| **CWL** | YAML | 中等 | 标准规范、跨平台 | 写起来啰嗦、生态被 Nextflow 挤压 | 部分机构内部 |
| 通用编排（Argo / Airflow / Prefect / Dagster） | Python/YAML | — | 与公司数据平台统一 | 不解决生信工具的容器与资源模型 | 药企/生信公司的交付平台 |

**结论**：
- 要**跑现成最佳实践** → nf-core（首选，尤其转录组/变异/单细胞）
- 要**自己改造、快速迭代** → Snakemake
- 完全**不想碰命令行** → Galaxy
- 医院/临检/合规交付 → nf-core + 容器 + 版本锁定（业内事实标准）

---

## 三、nf-core：现成流程的主仓库（162 条）

官网：<https://nf-co.re/pipelines> ｜ 培训：<https://training.nextflow.io/>

### 3.1 它是怎么组织的

```
nf-core/<pipeline>
├── main.nf              # 主流程，串起 subworkflows
├── workflows/           # 子流程（可复用）
├── modules/nf-core/     # 每个工具一个 module（含 container 声明 + 测试）
├── conf/                # base / modules / test 配置
├── assets/schema_input.json   # 样本表 schema（会校验你的 csv）
├── docs/                # 用法、参数、输出说明
└── tests/               # test profile（极小数据，跑通即环境 OK）
```

**关键概念**
| 概念 | 含义 |
|---|---|
| `-profile` | 运行配置组合：`test`（极小数据自检）、`docker`/`singularity`/`conda`（环境）、`slurm`/`aws`/`google`（调度） |
| samplesheet.csv | 每个流程有自己的列规范（会自动校验，报错会告诉你缺哪列） |
| `-r 版本号` | **必须锁版本**，否则哪天跑出不同结果 |
| `-resume` | 断点续跑，只重算失败/新增的步骤 |
| `work/` 目录 | 中间结果（每个任务一个哈希目录）；`-w` 可指定位置 |
| `pipeline_info/` | 运行后自动生成：软件版本、执行报告、时间线、资源消耗 —— **投稿/交付必附** |

### 3.2 安装与自检命令（Linux/WSL 内执行）

```bash
# 1) Java 17+ 与 Nextflow
java -version
curl -s https://get.nextflow.io | bash
sudo mv nextflow /usr/local/bin/ && nextflow -version

# 2) nf-core 工具（用于查清单、建流程、拉样本表模板）
pip install nf-core          # 或 conda install -c bioconda nf-core
nf-core pipelines list       # 列出全部 162 条（旧版命令：nf-core list）
nf-core pipelines info rnaseq

# 3) 用官方极小数据自检环境（5 分钟，不用真实数据）
nextflow run nf-core/rnaseq -r 3.28.0 -profile test,docker --outdir ./test_rnaseq -resume
```

### 3.3 真实数据跑 RNA-seq（最常用的一条）

`samplesheet.csv`：
```csv
sample,fastq_1,fastq_2,strandedness
Ctrl_1,/data/raw/Ctrl_1_R1.fq.gz,/data/raw/Ctrl_1_R2.fq.gz,reverse
Ctrl_2,/data/raw/Ctrl_2_R1.fq.gz,/data/raw/Ctrl_2_R2.fq.gz,reverse
Treat_1,/data/raw/Treat_1_R1.fq.gz,/data/raw/Treat_1_R2.fq.gz,reverse
```

```bash
nextflow run nf-core/rnaseq -r 3.28.0 \
  -profile docker \
  --input samplesheet.csv \
  --outdir results/rnaseq \
  --genome GRCh38 \
  --aligner star_salmon \
  --pseudo_aligner salmon \
  -c my_slurm.config \
  -resume
```

- `--genome GRCh38`：用 AWS iGenomes 现成索引（免自己建，但下 30 GB）
- 自建参考：`--fasta genome.fa --gtf genes.gtf --gff ...`（首次会建 STAR index，内存 ≥ 32 GB）
- 物种不在 iGenomes：`--fasta/--gtf` 走自定义

`my_slurm.config`（HPC 用）：
```groovy
process {
    executor = 'slurm'
    queue    = 'normal'
    cpus     = { 4 * task.attempt }
    memory   = { 8.GB * task.attempt }
    errorStrategy = { task.exitStatus in [137,140] ? 'retry' : 'finish' }
    maxRetries = 2
}
executor { queueSize = 50; submitRateLimit = '10 sec' }
singularity { enabled = true; autoMounts = true }
```

### 3.4 精选：30 条最值得知道 nf-core 流程

| 方向 | pipeline | 版本 | ⭐ | 干什么 |
|---|---|---|---|---|
| RNA-seq 主力 | `rnaseq` | 3.28.0 | 1411 | STAR/Salmon 定量 + 全面 QC |
| 差异丰度 | `differentialabundance` | 2.0.0 | 98 | 矩阵→差异→富集→报告一条龙 |
| 可变剪接 | `rnasplice` | 2.0.1 | 70 | 剪接事件分析 |
| 融合基因 | `rnafusion` | 4.2.0 | 177 | STAR-Fusion/Arriba 等集成 |
| 单细胞 | `scrnaseq` | 4.2.0 | 366 | 10x/DropSeq/SmartSeq 上游 |
| 单细胞下游 | `scdownstream` | dev | 118 | QC/整合/可视化 |
| 空间 | `spatialvi` / `spatialaxe` | dev / 1.0.1 | 82 / 46 | Visium / Xenium |
| 变异（通用） | `sarek` | 3.12.0 | 623 | germline+somatic 全流程 |
| 罕见病 | `raredisease` | 4.0.0 | 127 | WGS/WES 变异 + ACMG 打分 |
| 肿瘤 | `oncoanalyser` | 3.0.0 | 130 | DNA+RNA 综合报告 |
| HLA 分型 | `hlatyping` | 2.2.0 | 81 | 精准 HLA typing |
| 变异评测 | `variantbenchmarking` | 1.6.1 | 54 | 与真值集比准确率 |
| ChIP-seq | `chipseq` | 2.1.0 | 248 | peak + 差异 + QC |
| ATAC-seq | `atacseq` | 2.1.2 | 236 | peak + QC |
| CUT&RUN | `cutandrun` | 3.2.2 | 116 | spike-in 归一 |
| 甲基化 | `methylseq` | 4.2.0 | 201 | Bismark 全套 |
| Hi-C | `hic` | 3.0.0 | 115 | 构象分析 |
| 宏基因组组装 | `mag` | 5.5.0 | 326 | 组装+分箱+MAG 质控 |
| 扩增子 | `ampliseq` | 3.1.0 | 265 | DADA2 + QIIME2 |
| 宏基因组分类 | `taxprofiler` | 2.0.1 | 197 | Kraken2/MetaPhyLan 多工具 |
| 病毒 | `viralrecon` | 3.0.0 | 167 | 组装 + 变异（新冠起家） |
| 细菌组装注释 | `bacass` | 2.7.0 | 98 | 小基因组一条龙 |
| 功能基因筛查 | `funcscan` | 4.0.0 | 119 | 抗生素抗性/天然产物 |
| 蛋白结构 | `proteinfold` | 2.0.0 | 116 | AlphaFold2/ColabFold 批量 |
| 蛋白定量 | `quantms` / `proteomicslfq` | 1.2.0 / 1.0.0 | 34 / 37 | 质谱定量 |
| 免疫组库 | `airrflow` | 5.1.2 | 85 | BCR/TCR |
| 数据下载 | `fetchngs` | 1.13.0 | 201 | 从 SRA/ENA 拉数据自动建样本表 |
| 长读长 | `nanoseq` | 3.1.0 | 231 | ONT 拆样+比对 |
| 组装 | `genomeassembler` | 2.0.1 | 36 | ONT/HiFi 组装 |
| 古 DNA | `eager` | 2.5.3 | 216 | 古 DNA 全套 |
| 泛基因组 | `pangenome` | 1.1.3 | 109 | 图泛基因组 |
| QC 专用 | `seqinspector` | 1.1.2 | 28 | 只做 QC 的一堆工具 |

> 全部 162 条（按 9 个方向分类、带说明）见 `nf-core-按方向分类-162条.md`。
> 注意：带 `dev` 的流程没有正式发版，**不要用于生产**。

---

## 四、Snakemake：Python 原生的第二极（目录 483 条）

官方目录：<https://snakemake.github.io/snakemake-workflow-catalog/>

### 4.1 一个能跑的最小 Snakefile（RNA-seq 本体）

```python
configfile: "config.yaml"
SAMPLES = config["samples"]

rule all:
    input:
        expand("results/qc/{sample}.html", sample=SAMPLES),
        "results/multiqc/multiqc_report.html"

rule fastp:
    input:
        r1="raw/{sample}_R1.fq.gz",
        r2="raw/{sample}_R2.fq.gz"
    output:
        r1="trim/{sample}_R1.fq.gz",
        r2="trim/{sample}_R2.fq.gz",
        json="results/fastp/{sample}.json"
    threads: 8
    log: "logs/fastp/{sample}.log"
    shell:
        "fastp -i {input.r1} -I {input.r2} -o {output.r1} -O {output.r2} "
        "-j {output.json} -w {threads} 2> {log}"

rule star_align:
    input: "trim/{sample}_R1.fq.gz", "trim/{sample}_R2.fq.gz"
    output: "results/star/{sample}/{sample}.bam"
    threads: 16
    params: idx=config["star_index"]
    shell:
        "STAR --runThreadN {threads} --genomeDir {params.idx} "
        "--readFilesIn {input} --readFilesCommand zcat "
        "--outFileNamePrefix results/star/{wildcards.sample}/ --outSAMtype BAM SortedByCoordinate"

rule featurecounts:
    input:
        bams=expand("results/star/{s}/{s}.bam", s=SAMPLES),
        gtf=config["gtf"]
    output: "results/counts/counts.txt"
    threads: 8
    shell:
        "featureCounts -T {threads} -p -a {input.gtf} -o {output} {input.bams}"
```

执行：
```bash
snakemake -n                                  # dry-run 看 DAG 对不对
snakemake --cores all --use-conda             # 本机跑，自动建 conda 环境
snakemake --profile slurm                     # HPC
snakemake --use-singularity --singularity-args "--bind /data"   # 容器
snakemake --dag | dot -Tpng > dag.png         # 出流程图
```

### 4.2 直接借别人的流程

```bash
# Snakemake 官方部署工具
pip install snakedeploy
snakedeploy deploy-workflow --tag v3.1.2 \
  https://github.com/snakemake-workflows/rna-seq-star-deseq2 rnaseq_sd
cd rnaseq_sd && cat config/README.md   # 改样本表后跑
snakemake --cores all --use-conda
```

### 4.3 目录里最值得用的 10 条（按 ⭐）

| 仓库 | ⭐ | 用途 | 更新 |
|---|---|---|---|
| `snakemake-workflows/rna-seq-star-deseq2` | 373 | RNA-seq + DESeq2（最常用） | 2026-10 |
| `franciscozorrilla/metaGEM` | 262 | 基因组尺度代谢模型 | 2026-05 |
| `snakemake-workflows/dna-seq-gatk-variant-calling` | 207 | GATK 最佳实践变异检测 | 2023-06（旧） |
| `cbg-ethz/V-pipe` | 147 | 病毒 NGS 分析 | 2026-06 |
| `moiexpositoalonsolab/grenepipe` | 102 | 从 FASTQ 到变异（人群/家系） | 2025-06 |
| `epigen/atacseq_pipeline` | 93 | ATAC-seq 全套 | 2025-11 |
| `snakemake-workflows/dna-seq-varlociraptor` | 90 | 概率模型变异检测 | 2026-11 |
| `snakemake-workflows/rna-seq-kallisto-sleuth` | 69 | 快速定量路线 | 2026-10 |
| `epigen/dea_limma` `epigen/enrichment_analysis` | 62 / 77 | 差异分析 / 区域富集（MrBiomics 模块） | 2026-08 |
| `snakemake-workflows/snakemake-workflow-template` | 126 | 写自己流程的脚手架 | 2026-03 |

> 全 483 条见 `snakemake-catalog-483.csv`（含 tags、更新时间、stars）。
> 目录里混了非生物领域的工作流（如卫星影像、基础设施风险评估），选之前看描述。

---

## 五、Galaxy：完全不写代码的路线

- 国际主站：<https://usegalaxy.org> ｜ 中国镜像：<https://usegalaxy.cn>（可用但资源有限）
- 官方培训（中文/英文图文教程，带真数据）：<https://training.galaxyproject.org/>
- 每条公开工作流都能"一键复制到自己历史记录"再改参数
- 适合：湿实验人员、教学、小数据快速试、把流程发给合作方

**局限**：数据量大或工具多时慢；复杂参数暴露不全；不适合批量生产。

---

## 六、WDL + Cromwell / Terra

- GATK 官方 best-practices WDL：<https://github.com/gatk-workflows>
- Terra 平台（Broad）：<https://app.terra.bio> —— 图形界面点几下，在云端跑 WDL，数据和算力按量付费
- 临床/大项目常用；国内访问受限，一般用本地 Cromwell + SLURM

---

## 七、国内生态（现实里你会遇到的）

| 类型 | 代表 | 特点 |
|---|---|---|
| 测序公司交付平台 | 华大（BGI 在线分析）、诺禾致源、百迈客、基迪奥、美吉 | 项目配套，图形化，点选分析，**黑箱**（参数不可见），按项目收费 |
| 免费在线小工具 | **SangerBox**、**ImageGP**、**OmicShare**、MetaboAnalyst、TBtools（本地） | 出图/富集/差异，10 分钟出结果，适合出预实验图 |
| 一体化云平台 | 华为云/阿里云批量计算、GeneDock、OmicsCloud | 按量付费、需要自己配流程 |
| 中文社区资源 | 生信技能树、生信菜鸟团、陈连福基因组 | 教程与脚本 |

**建议**：预实验/出图用 SangerBox/ImageGP 没问题；**投文章或做生产必须自己跑可复现的流程**（审稿人问"用什么版本跑的"，云平台黑箱答不上来）。

---

## 八、选型决策树（照着走就行）

```
你有 Linux 环境吗？
├─ 没有 → 先解决这个（见 04 号文档：Windows 装 WSL2）
└─ 有
   ├─ 只想快速出图、样本 < 10、不投稿 → SangerBox / ImageGP / Galaxy
   ├─ 有现成最佳实践能覆盖（转录组/变异/单细胞/宏基因组/表观）
   │   → nf-core（锁版本 + 容器），首选
   ├─ 要改流程结构 / 加自定义步骤
   │   → 复制 nf-core 流程改（nf-core pipelines create 拉模板）
   │     或 Snakemake 从零写（Python 熟的话更快）
   ├─ 医院/临检/需要报告与审计
   │   → nf-core + Docker/Singularity + 版本锁定 + pipeline_info 归档
   └─ 要接公司数据平台
       → Nextflow 的 -with-trace/-with-report 输出 + Argo/Airflow 调度
```

---

## 九、三条最实用的"今天就能跑"的命令

```bash
# ① 自检环境（不占空间，用官方极小数据）
nextflow run nf-core/rnaseq -r 3.28.0 -profile test,docker --outdir ./t -resume

# ② 从公共数据库拉一个真实数据集（自动生成样本表）
nextflow run nf-core/fetchngs -r 1.13.0 -profile docker \
  --input ids.csv --outdir results/fetch     # ids.csv 里放 SRR/PRJNA 编号

# ③ 单细胞上游（10x 原始 fastq）
nextflow run nf-core/scrnaseq -r 4.2.0 -profile docker \
  --input samplesheet.csv --outdir results/sc --aligner cellranger
```

---

## 十、工作流使用中的常见坑

| 坑 | 现象 | 解法 |
|---|---|---|
| 不锁版本 | 三个月后结果不一样 | 永远带 `-r 3.28.0`，记进论文 Methods |
| 内存不够 | STAR 建索引被杀（exit 137） | 建索引 ≥ 32 GB；`--max_memory` 提高；`errorStrategy` 设 retry |
| 路径含中文/空格 | 各种莫名报错、容器挂载失败 | **工作目录全用英文**（见 04 号文档的警告） |
| 磁盘爆 | work/ 目录吃掉几百 GB | `-w /data/work` 放数据盘；跑完 `nextflow clean -f` |
| 样本表错 | 启动就 schema 报错 | 用官方 samplesheet 模板逐列填，strandedness 别猜（看建库方式） |
| 容器权限 | docker 报 permission denied | 加用户到 docker 组，或改用 singularity |
| 云端成本失控 | 一晚上几百刀 | 先 `-profile test`，再小样本，再全量；`queueSize` 限并发 |
| 中文 Windows 换行 | 脚本 `\r` 报错 | `dos2unix`，或在 WSL 里 `sed -i 's/\r$//'` |
| 结果不可复现 | 审稿人复现不了 | 保留 `pipeline_info/`（软件版本 + 执行报告） |

---

## 十一、如果你要自己写一条流程

**推荐路径**：不要从零写，从模板起：

```bash
# Nextflow 官方模板
nf-core pipelines create -n mypipeline -d "my rna-seq pipeline" -a "YourName"

# Snakemake 官方模板
snakedeploy deploy-workflow --tag v1.3.0 \
  https://github.com/snakemake-workflows/snakemake-workflow-template mypipe
```

两条铁律：
1. **每个工具一个容器**（`quay.io/biocontainers/工具:版本`），别用 `latest`
2. **先写 test profile**（3 个样本的最小数据），保证别人 clone 下来 5 分钟能跑通
