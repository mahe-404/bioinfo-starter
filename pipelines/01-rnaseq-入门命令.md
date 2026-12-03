# 04_流程 · 一条 RNA-seq 从头到尾（可直接复制的命令清单）

> 目标：拿到 FASTQ → 出差异基因表和富集图。
> 环境假设：WSL2 + Ubuntu + mamba 环境 `bioinfo` 已装好（见 04 号文档）。

---

## 第 0 步：建项目骨架

```bash
mkdir -p ~/proj/rnaseq_demo/{raw,qc,trim,align,counts,results,logs}
cd ~/proj/rnaseq_demo
conda activate bioinfo
```

---

## 第 1 步：拿数据（两种方式）

### A. 从 GEO / SRA 拉（推荐用于练习）

```bash
# 1) 找到 GSE 编号后，把 GSE 转成 SRR 列表（用 nf-core/fetchngs 最省事）
cat > ids.csv <<'EOF'
GSE123456
EOF

nextflow run nf-core/fetchngs -r 1.13.0 -profile conda \
  --input ids.csv --outdir results/fetch -resume

# 产物：results/fetch/fastq/*.fastq.gz  和  samplesheet.csv
```

### B. 手动下载单个 SRR

```bash
mamba install -c bioconda sra-tools kingfisher -y
prefetch SRR1234567 -O raw/
fasterq-dump --split-files --gzip -O raw/ raw/SRR1234567
```

---

## 第 2 步：质控与去接头

```bash
# 批量（把 *_1.fq.gz / *_2.fq.gz 换成你的命名）
for r1 in raw/*_1.fq.gz; do
  s=$(basename "$r1" _1.fq.gz)
  fastp -i raw/${s}_1.fq.gz -I raw/${s}_2.fq.gz \
        -o trim/${s}_R1.fq.gz -O trim/${s}_R2.fq.gz \
        -j qc/${s}.fastp.json -h qc/${s}.fastp.html \
        -w 8 -q 20 -u 30 -l 36 \
        --detect_adapter_for_pe
done

# FastQC + MultiQC 汇总
fastqc -t 16 -o qc trim/*.fq.gz
multiqc qc -o qc/multiqc
```

**看什么**：每碱基质量 > 28、接头含量、重复率、GC 是否偏移（污染？）、read 长度分布。

---

## 第 3 步：比对 + 计数（路线一：HISAT2）

```bash
# 3.1 建索引（一次，约 2 小时，8 线程，峰值内存 ~10 GB —— 本机够）
cd ~/ref
hisat2-build -p 8 genome.fa hisat2_idx/hg38
# 提取剪接位点（显著提升比对率）
extract_splice_sites.py genes.gtf > hisat2_idx/splice_sites.txt

# 3.2 逐个样本比对
for s in $(ls trim/*_R1.fq.gz | xargs -n1 basename | sed 's/_R1.fq.gz//'); do
  hisat2 -p 16 --dta --rna-strandness RF \
    -x ~/ref/hisat2_idx/hg38 \
    -1 trim/${s}_R1.fq.gz -2 trim/${s}_R2.fq.gz \
    --known-splicesite-infile ~/ref/hisat2_idx/splice_sites.txt \
    2> logs/${s}.hisat2.log | samtools sort -@ 8 -o align/${s}.bam -
  samtools index align/${s}.bam
done

# 3.3 计数（基因水平）
featureCounts -p -T 16 -a ~/ref/genes.gtf -o counts/counts.txt align/*.bam
```

**看什么**：比对率 > 90%（真核）、唯一比对率、exonic/intronic/intergenic 比例。

---

## 第 3 步备选（路线二：Salmon，快 10 倍、内存小 —— 本机更友好）

```bash
# 建转录组索引（一次）
salmon index -t transcripts.fa -i ~/ref/salmon_idx -p 8

# 定量（每个样本 5 分钟级）
for s in $(ls trim/*_R1.fq.gz | xargs -n1 basename | sed 's/_R1.fq.gz//'); do
  salmon quant -i ~/ref/salmon_idx -l A \
    -1 trim/${s}_R1.fq.gz -2 trim/${s}_R2.fq.gz \
    -p 8 --validateMappings -o counts/salmon_${s}
done
# 合并成基因水平矩阵
mamba install -c bioconda tximport -y   # 或在 R 里用 tximport 汇总
```

---

## 第 4 步：差异分析（R）

```r
# 首次安装
if (!requireNamespace("BiocManager", quietly = TRUE)) install.packages("BiocManager")
BiocManager::install(c("DESeq2","clusterProfiler","org.Hs.eg.db","apeglm",
                       "EnhancedVolcano","pheatmap","ComplexHeatmap","fgsea"))

library(DESeq2); library(ggplot2)

# 4.1 读入 count
counts <- read.delim("counts/counts.txt", comment.char = "#", row.names = 1)
counts <- counts[, 6:ncol(counts)]                       # 去掉前 5 列注释
colnames(counts) <- sub("\\.bam$", "", basename(colnames(counts)))

# 4.2 样本信息（列名必须与 counts 一致）
coldata <- data.frame(
  row.names = colnames(counts),
  condition = factor(c("Ctrl","Ctrl","Ctrl","Treat","Treat","Treat"), levels = c("Ctrl","Treat"))
)

# 4.3 建对象 + 过滤低表达
dds <- DESeqDataSetFromMatrix(counts, coldata, design = ~ condition)
dds <- dds[rowSums(counts(dds) >= 10) >= 3, ]
dds <- DESeq(dds)

# 4.4 结果
res <- results(dds, contrast = c("condition","Treat","Ctrl"), alpha = 0.05)
res <- lfcShrink(dds, coef = "condition_Treat_vs_Ctrl", type = "apeglm")
summary(res)
write.csv(as.data.frame(res[order(res$padj),]), "results/DEG_all.csv")

# 4.5 火山图
library(EnhancedVolcano)
EnhancedVolcano(as.data.frame(res), lab = rownames(res),
  x = "log2FoldChange", y = "padj", pCutoff = 0.05, FCcutoff = 1,
  title = "Treat vs Ctrl")

# 4.6 热图（差异基因）
sig <- rownames(subset(res, padj < 0.05 & abs(log2FoldChange) > 1))
norm <- assay(rlog(dds, blind = FALSE))
pheatmap::pheatmap(norm[sig, ], scale = "row", cluster_rows = TRUE,
                   cluster_cols = TRUE, show_rownames = length(sig) < 60)

# 4.7 富集
library(clusterProfiler); library(org.Hs.eg.db)
gene <- bitr(sig, fromType = "SYMBOL", toType = "ENTREZID", OrgDb = org.Hs.eg.db)
ego <- enrichGO(gene$ENTREZID, OrgDb = org.Hs.eg.db, ont = "BP",
                pAdjustMethod = "BH", pvalueCutoff = 0.05, readable = TRUE)
dotplot(ego, showCategory = 20)
ekk <- enrichKEGG(gene$ENTREZID, organism = "hsa", pvalueCutoff = 0.05)

# 4.8 GSEA（不分阈值，用全基因排序）
gl <- sort(setNames(res$log2FoldChange, rownames(res)), decreasing = TRUE)
gse <- gseGO(gl, OrgDb = org.Hs.eg.db, ont = "BP", minGSSize = 15, pvalueCutoff = 0.05)
```

---

## 第 5 步：换成一键流程（同样的数据，重跑用 nf-core）

```bash
# samplesheet.csv
# sample,fastq_1,fastq_2,strandedness
# Ctrl_1,/abs/path/Ctrl_1_R1.fq.gz,/abs/path/Ctrl_1_R2.fq.gz,reverse
# ...

nextflow run nf-core/rnaseq -r 3.28.0 \
  -profile conda \
  --input samplesheet.csv --outdir results/nfcore \
  --fasta ~/ref/genome.fa --gtf ~/ref/genes.gtf \
  --aligner hisat2 --pseudo_aligner salmon \
  --skip_biotype_qc --max_memory '14.GB' --max_cpus 16 \
  -resume

# 然后接差异分析（直接用 nf-core 的 counts 或走 differentialabundance）
nextflow run nf-core/differentialabundance -r 2.0.0 -profile conda \
  --input samplesheet.csv \
  --matrix results/nfcore/star_salmon/salmon.merged.gene_counts.tsv \
  --contrasts contrasts.csv \
  --gtf ~/ref/genes.gtf \
  --outdir results/diff -resume
```

`contrasts.csv`：
```csv
id,variable,reference,target
Treat_vs_Ctrl,condition,Ctrl,Treat
```

---


| 工具 | 建议 |
|---|---|
| HISAT2 建索引 | `-p 8`，峰值约 10 GB，可行 |
| STAR 建索引 | **不要做**（需 30 GB+）；必须用时加 `--genomeSAindexNbases 14 --genomeChrBinNbits 18` 也只到"勉强" |
| STAR 比对 | `--runThreadN 8 --limitBAMsortRAM 8000000000` |
| Salmon | 完全够用，`-p 8` |
| GATK HaplotypeCaller | 单样本 WGS 峰值约 4 GB，可跑；多样本联合分型要分批 |
| 单细胞 cellranger | 官方建议 32 GB，本机只能跑小数据集；建议改用 `--aligner star solo` 或上云 |

**省内存三招**：① 用 Salmon/HISAT2 代替 STAR；② `--max_memory` / `--max_cpus` 显式限制；③ work 目录放 D 盘并定期 `nextflow clean -f`。
