# nf-core 162 条流程 · 按方向分类

> 数据来源：https://nf-co.re/pipelines.json （抓取于 2026-12-01）
> 版本列为该流程最新 release tag，`dev` 表示尚未正式发版（不稳定，别用于生产）。
> 全量 CSV：`nf-core-pipelines-162.csv`（含 topics / 推送时间 / stars）
## nf-core 全量 162 条 · 按方向分类


### 转录组 / RNA（bulk）（13 条）

| pipeline | 版本 | ⭐ | 说明 |
|---|---|---|---|
| `circrna` | dev | 61 | circRNA quantification, differential expression analysis and miRNA target prediction of RNA-Seq data |
| `dartseq` | dev | 0 | Pipeline for m6A detection in RNAseq data |
| `differentialabundance` | 2.0.0 | 98 | Differential abundance analysis for feature/ observation matrices from platforms such as RNA-seq |
| `dualrnaseq` | 1.0.0 | 25 | Analysis of Dual RNA-seq data - an experimental method for interrogating host-pathogen interactions through si |
| `isoseq` | 3.0.1 | 57 | Genome annotation with PacBio Iso-Seq. Takes raw subreads as input, generate Full Length Non Chemiric (FLNC) s |
| `riboseq` | 2.0.0 | 39 | Pipeline for the analysis of ribosome profiling, or Ribo-seq (also named ribosome footprinting) data. |
| `rnaseq` | 3.28.0 | 1411 | RNA sequencing analysis pipeline using STAR, RSEM, HISAT2 or Salmon with gene/isoform counts and extensive qua |
| `rnasplice` | 2.0.1 | 70 | rnasplice is a bioinformatics pipeline for RNA-seq alternative splicing analysis |
| `rnavar` | 1.3.0 | 62 | gatk4 RNA variant calling pipeline |
| `scflow` | dev | 25 | Please consider using/contributing to https://github.com/nf-core/scdownstream |
| `scnanoseq` | 1.3.0 | 57 | Single-cell/nuclei pipeline for data derived from Oxford Nanopore and 10X Genomics |
| `scrnaseq` | 4.2.0 | 366 | Single-cell RNA-Seq pipeline for barcode-based protocols such as 10x, DropSeq or SmartSeq, offering a variety  |
| `smrnaseq` | 2.4.1 | 104 | A small-RNA sequencing analysis pipeline |

### 单细胞与空间组学（3 条）

| pipeline | 版本 | ⭐ | 说明 |
|---|---|---|---|
| `scdownstream` | dev | 118 | A single cell transcriptomics pipeline for QC, integration and making the data presentable |
| `spatialaxe` | 1.0.1 | 46 | A bioinformatics best-practice processing and quality control pipeline for Xenium and Artera data |
| `spatialvi` | dev | 82 | Pipeline for processing spatially-resolved gene counts with spatial coordinates and image data. Designed for 1 |

### 基因组变异 / 临床（11 条）

| pipeline | 版本 | ⭐ | 说明 |
|---|---|---|---|
| `circdna` | 1.1.0 | 35 | Pipeline for the identification of extrachromosomal circular DNA (ecDNA) from Circle-seq, WGS, and ATAC-seq da |
| `deepvariant` | 1.0 | 40 | Please consider using/contributing to https://github.com/nf-core/sarek |
| `exoseq` | dev | 16 | Please consider using/contributing to https://github.com/nf-core/sarek |
| `hlatyping` | 2.2.0 | 81 | Precision HLA typing from next-generation sequencing data |
| `longraredisease` | 1.0.0 | 15 | Long read sequencing pipeline to identify variants in patients with neurodevelopmental disorders |
| `oncoanalyser` | 3.0.0 | 130 | A comprehensive cancer DNA/RNA analysis and reporting pipeline |
| `raredisease` | 4.0.0 | 127 | Call and score variants from WGS/WES of rare disease patients. |
| `sarek` | 3.12.0 | 623 | Analysis pipeline to detect germline or somatic variants (pre-processing, variant calling and annotation) from |
| `tumourevo` | 1.0.0 | 23 | Analysis pipeline to model tumour clonal evolution from WGS data (driver annotation, quality control of copy n |
| `variantbenchmarking` | 1.6.1 | 54 | Pipeline to evaluate and validate the accuracy of variant calling methods in genomic research |
| `variantprioritization` | 1.0.0 | 17 | Bioinformatics analysis pipeline for the functional annotation and translation of somatic SNVs/InDels and copy |

### 表观遗传 / 染色质构象（11 条）

| pipeline | 版本 | ⭐ | 说明 |
|---|---|---|---|
| `atacseq` | 2.1.2 | 236 | ATAC-seq peak-calling and QC analysis pipeline |
| `chipseq` | 2.1.0 | 248 | ChIP-seq peak-calling, QC and differential analysis pipeline. |
| `cutandrun` | 3.2.2 | 116 | Analysis pipeline for CUT&RUN and CUT&TAG experiments that includes QC, support for spike-ins, IgG controls, p |
| `epigenomesegmentation` | dev | 1 | An nf-core pipeline for epigenome segmentation using EpiSegMix/Meth — a hidden Markov model with flexible read |
| `hic` | 3.0.0 | 115 | Analysis of Chromosome Conformation Capture data (Hi-C) |
| `hicar` | 1.0.0 | 14 | Pipeline for HiCAR data, a robust and sensitive multi-omic co-assay for simultaneous measurement of transcript |
| `methylseq` | 4.2.0 | 201 | Methylation (Bisulfite-Sequencing) analysis pipeline using Bismark/bwa-meth + MethylDackel or bwa-mem + rastai |
| `mnaseseq` | 1.0.0 | 13 | MNase-seq analysis pipeline using BWA and DANPOS2. |
| `omicsgenetraitassociation` | dev | 11 | A nextflow pipeline which integrates multiple omic data streams and performs coordinated analysis |
| `rarevariantburden` | dev | 2 | Pipeline for performing consistent summary count based rare variant burden test, which is useful when we only  |
| `sammyseq` | dev | 4 | Pipeline for Sequential Analysis of MacroMolecules accessibilitY sequencing (SAMMY-seq) data, to analyze chrom |

### 微生物 / 宏基因组 / 病毒（20 条）

| pipeline | 版本 | ⭐ | 说明 |
|---|---|---|---|
| `ampliseq` | 3.1.0 | 265 | Amplicon sequencing analysis workflow using DADA2 and QIIME2 |
| `bacass` | 2.7.0 | 98 | Simple bacterial assembly and annotation pipeline |
| `bacmodel` | 1.0.1 | 8 | Systems-based bacterial functional modeling pipeline |
| `bactmap` | 1.0.0 | 67 | A mapping-based pipeline for creating a phylogeny from bacterial whole genome sequences |
| `funcscan` | 4.0.0 | 119 | (Meta-)genome screening for functional and natural product gene sequences |
| `imcyto` | 1.0.0 | 26 | Image Mass Cytometry analysis pipeline |
| `lsmquant` | 1.0.3 | 6 | A pipeline for processing and analysis of light-sheet microscopy images. |
| `mag` | 5.5.0 | 326 | Assembly and binning of metagenomes |
| `magmap` | 1.3.1 | 13 | Best-practice analysis pipeline for mapping reads to a (large) collections of genomes |
| `mcmicro` | 2.0.0 | 36 | An end-to-end processing pipeline that transforms multi-channel whole-slide images into single-cell data. |
| `meerpipe` | dev | 11 | nf-core/meerpipe is a astronomy pipeline that processes MeerKAT pulsar data to produce images and data product |
| `metapep` | 1.0.0 | 12 | From metagenomes to epitopes and beyond |
| `metatdenovo` | 2.0.0 | 37 | Assembly and annotation of metatranscriptomic or metagenomic data for prokaryotic, eukaryotic and viruses. |
| `molkart` | 1.2.0 | 14 | A pipeline for processing Molecular Cartography data from Resolve Bioscience (combinatorial FISH) |
| `pathogensurveillance` | 1.1.0 | 64 | Surveillance of pathogens using population genomics and sequencing |
| `rangeland` | 1.0.0 | 11 | Pipeline for remotely sensed imagery. The pipeline processes satellite imagery alongside auxiliary data in mul |
| `readsimulator` | 1.0.1 | 36 | A pipeline to simulate sequencing reads, such as Amplicon, Target Capture, Metagenome, and Whole genome data. |
| `taxprofiler` | 2.0.1 | 197 | Highly parallelised multi-taxonomic profiling of shotgun short- and long-read metagenomic data |
| `viralmetagenome` | 1.2.0 | 42 | A nf-core pipeline for untargeted whole genome reconstruction with iSNV detection from metagenomic samples. |
| `viralrecon` | 3.0.0 | 167 | Assembly and intrahost/low-frequency variant calling for viral samples |

### 蛋白组 / 结构 / 免疫组库（8 条）

| pipeline | 版本 | ⭐ | 说明 |
|---|---|---|---|
| `airrflow` | 5.1.2 | 85 | B-cell and T-cell Adaptive Immune Receptor Repertoire (AIRR) sequencing analysis pipeline using the Immcantati |
| `epitopeprediction` | 3.2.0 | 56 | A bioinformatics best-practice analysis pipeline for epitope prediction and annotation |
| `genomeannotator` | dev | 44 | Pipeline for the identification of (coding) gene structures in draft genomes. |
| `mhcquant` | 3.3.0 | 50 | Identify and quantify MHC eluted peptides from mass spectrometry raw data |
| `proteinfold` | 2.0.0 | 116 | Protein 3D structure prediction pipeline |
| `proteomicslfq` | 1.0.0 | 37 | Proteomics label-free quantification (LFQ) analysis pipeline |
| `quantms` | 1.2.0 | 34 | Quantitative mass spectrometry workflow. Currently supports proteomics experiments with complex experimental d |
| `rnastructurome` | 1.1.0 | 9 | a bioinformatics pipeline for analysing chemical high-throughput RNA structure-probing data |

### 组装 / 注释 / 比较基因组（15 条）

| pipeline | 版本 | ⭐ | 说明 |
|---|---|---|---|
| `denovohybrid` | dev | 8 | UNDER CONSTRUCTION: Hybrid genome assembly pipeline using a combination of long and short sequencing reads |
| `denovotranscript` | 1.2.1 | 29 | A pipeline for de novo transcriptome assembly of paired-end short reads from bulk RNA-seq |
| `genomeannotation` | dev | 0 |  |
| `genomeassembler` | 2.0.1 | 36 | Assembly and scaffolding of haploid / unphased genomes from long ONT or PacBio HiFi reads |
| `genomeqc` | 1.0.1 | 27 | Compare the quality of multiple genomes, along with their annotations. |
| `genomeskim` | dev | 5 | QC and filtering of genome skims, followed by organelle assembly and/or genome analysis |
| `multiplesequencealign` | 1.1.1 | 42 | A pipeline to run and systematically evaluate Multiple Sequence Alignment (MSA) methods. |
| `ncrnannotator` | dev | 2 | nf-core pipeline for genome-level ncRNA annotation using Infernal |
| `neutronstar` | 1.0.0 | 3 | De novo assembly pipeline for 10X linked-reads using Supernova |
| `pairgenomealign` | 3.0.5 | 11 | Pairwise genome comparison pipeline using the LAST software to align a list of query genomes to a target genom |
| `pangenome` | 1.1.3 | 109 | Renders a collection of sequences into a pangenome graph. https://doi.org/10.1093/bioinformatics/btae609. |
| `phageannotator` | dev | 19 | Pipeline for identifying, annotation, and quantifying phage sequences in (meta)-genomic sequences. |
| `proteinannotator` | 1.2.0 | 16 | Generation of sequence-level annotations for amino acid sequences |
| `reportho` | 1.1.0 | 12 | nf-core pipeline for comparative analysis of ortholog predictions |
| `vipr` | dev | 14 | Assembly and intrahost / low-frequency variant calling for viral samples |

### 数据获取 / 质控 / 拆样（12 条）

| pipeline | 版本 | ⭐ | 说明 |
|---|---|---|---|
| `clipseq` | 1.0.0 | 27 | CLIP sequencing analysis pipeline for QC, pre-mapping, genome mapping, UMI deduplication, and multiple peak-ca |
| `createtaxdb` | 3.2.0 | 22 | Parallelised and automated construction of metagenomic classifier databases of different tools |
| `demultiplex` | 1.8.0 | 61 | Demultiplexing pipeline for sequencing data |
| `eager` | 2.5.3 | 216 | A fully reproducible and state-of-the-art ancient DNA analysis pipeline |
| `evexplorer` | dev | 1 | nf-core/evexplorer is a pipeline for analyzing RNA data from extracellular vesicles, compatible with technolog |
| `fetchngs` | 1.13.0 | 201 | Pipeline to fetch metadata and raw FastQ files from public databases |
| `hadge` | 1.0.0 | 26 | Comprehensive pipeline for donor demultiplexing in single cell |
| `hgtseq` | 1.1.0 | 27 | A pipeline to investigate horizontal gene transfer from NGS data |
| `nanoseq` | 3.1.0 | 231 | Nanopore demultiplexing, QC and alignment pipeline |
| `proteogenomicsdb` | 1.0.0 | 7 | The ProteoGenomics database generation workflow creates different protein databases for ProteoGenomics data an |
| `ribomsqc` | 1.0.0 | 1 | QC pipeline that monitors mass spectrometer performance in ribonucleoside analysis |
| `seqinspector` | 1.1.2 | 28 | Dedicated QC-only pipeline for sequencing data. The pipeline will run a (potentially large) set of QC tools an |

### 其他专用（69 条）

| pipeline | 版本 | ⭐ | 说明 |
|---|---|---|---|
| `abotyper` | 1.0.0 | 5 | A pipeline for characterising the Human Blood Group and Red Cell Antigens using Oxford Nanopore third-generati |
| `alleleexpression` | dev | 2 | Alleleexpression is a nf-core pipeline for allele-specific expression (ASE) analysis using STAR-WASP for align |
| `bamtofastq` | 2.2.1 | 32 | Converts bam or cram files to fastq format and does quality control. |
| `cageseq` | 1.0.2 | 11 | CAGE-sequencing analysis pipeline with trimming, alignment and counting of CAGE tags. |
| `callingcards` | 1.0.0 | 5 | A pipeline for processing calling cards data |
| `captnseq` | dev | 0 | CAPTn-seq is an extended Tn-seq pipeline that goes 1) from raw reads to gene essentiality then 2) to gene-gene |
| `cellpainting` | dev | 12 |  |
| `coproid` | 2.0.1 | 13 | Coprolite host Identification pipeline |
| `createpanelrefs` | 1.1.0 | 11 | Generate Panel of Normals, models or other similar references from lots of samples |
| `crisprseq` | 2.3.0 | 65 | A pipeline for the analysis of CRISPR edited data. It allows the evaluation of the quality of gene editing exp |
| `crisprvar` | dev | 5 | [WIP] Evaluate outcomes from genome editing experiments |
| `daamicrobiome` | dev | 0 | Microbiome differential abundance consensus pipeline |
| `datasync` | 1.0.2 | 11 | nf-core/datasync is a system operation pipeline that provides several workflows for handling system operation  |
| `ddamsproteomics` | dev | 4 | Quantitative shotgun MS proteomics |
| `deepmodeloptim` | dev | 32 | Stochastic Testing and Input Manipulation for Unbiased Learning Systems |
| `deepmutscan` | 1.0.0 | 5 | nf-core/deepmutscan is a reproducible, scalable, and community-curated pipeline for analyzing deep mutational  |
| `demo` | 1.2.0 | 16 | nf-core/demo is a simple nf-core style bioinformatics pipeline for workshops and demos. |
| `detaxizer` | 1.4.0 | 26 | A pipeline to identify (and remove) certain sequences from raw genomic data. Default taxon to identify (and re |
| `diaproteomics` | 1.2.4 | 22 | Automated quantitative analysis of DIA proteomics mass spectrometry measurements. |
| `diseasemodulediscovery` | dev | 6 | A pipeline for network-based disease module identification. |
| `drop` | 1.0.0 | 14 | Pipeline to find aberrant events in RNA-Seq data, useful for diagnosis of rare disorders |
| `drugresponseeval` | 1.4.0 | 32 | Pipeline for testing drug response prediction models in a statistically and biologically sound way. |
| `fastqrepair` | 1.1.1 | 9 | A pipeline that can be used to recover corrupted FASTQ.gz files, drop or fix uncompliant reads, remove unpaire |
| `fastquorum` | 2.0.0 | 29 | Pipeline to produce consensus reads using unique molecular indexes/barcodes (UMIs) |
| `funcprofiler` | 1.0.0 | 3 | Read-based functional profiling of microbiome sequencing data |
| `genephylo` | dev | 0 |  |
| `genephylomodeler` | dev | 1 | A bioinformatics pipeline that fits evolutionary models and detects natural selection from multiple sequence a |
| `genomicrelatedness` | dev | 2 | Bioinformatics pipeline for estimating genetic relatedness from low-coverage whole-genome sequencing (sWGS) da |
| `gwas` | dev | 28 | UNDER CONSTRUCTION: A pipeline for Genome Wide Association Studies |
| `kmermaid` | 0.1.0-alpha | 24 | k-mer similarity analysis pipeline |
| `liverctanalysis` | dev | 0 | UNDER CONSTRUCTION: pipeline for liver CT analysis |
| `lncpipe` | dev | 33 | UNDER DEVELOPMENT--- Analysis of long non-coding RNAs from RNA-seq datasets |
| `marsseq` | 1.0.3 | 9 | MARS-seq v2 pre-processing pipeline with velocity |
| `metaboigniter` | 2.0.1 | 24 | Pre-processing of mass spectrometry-based metabolomics data with quantification and identification based on MS |
| `methylarray` | dev | 10 | Process methylation data from Illumina arrays. Pre-processing, quality checks, confounder check and DMPs (diff |
| `methylong` | 2.0.0 | 25 | Extract methylation calls from long reads (ONT/ PacBio) |
| `mitodetect` | dev | 7 | A-Z analysis of mitochondrial NGS data |
| `moleculardynamics` | dev | 3 |  |
| `mspepid` | dev | 5 | This pipeline performs the peptide identification of MS2 spectra from a proteomics experiment. For this, diffe |
| `nanostring` | 2.1.0 | 19 | An analysis pipeline for Nanostring nCounter expression data. |
| `nascent` | 2.3.0 | 25 | Nascent Transcription Processing Pipeline |
| `pacsomatic` | dev | 3 | Nextflow pipeline for PacBio HiFi tumor/normal somatic genomics |
| `pacvar` | 1.1.0 | 16 | Longread PacBio sequencing processing for WGS and PureTarget |
| `panoramaseq` | dev | 0 | a pipeline to process sequencing based spatial transccriptomics data from in-situ arrays |
| `pathogenepidemiology` | dev | 4 | [DEVELOPMENT UNDERWAY] A profile-based pipeline for genomic epidemiological analysis of predefined pathogens. |
| `phaseimpute` | 1.1.0 | 36 | A bioinformatics pipeline to phase and impute genetic data |
| `phyloplace` | 2.4.0 | 13 | nf-core/phyloplace is a bioinformatics best-practice analysis pipeline that performs phylogenetic placement wi |
| `pixelator` | 7.0.0 | 15 | Pipeline to generate Proximity Network Assay data with Pixelator (Pixelgen Technologies AB) |
| `plasmodiumdrugres` | 1.0.0 | 3 | Pipeline for analyzing drug resistance markers from Plasmodium microhaplotype data. Translates variants into a |
| `proteinfamilies` | 2.6.0 | 23 | Generation and updating of protein families |
| `provenancereport` | 1.0.1 | 2 | Generate reproducible Quarto reports together with an audit trail of inputs, checksums, software versions, run |
| `radseq` | dev | 8 | Variant-calling pipeline for Restriction site-associated DNA sequencing (RADseq). |
| `references` | 0.1 | 24 | nf-core/references is a bioinformatics pipeline that build references, for multiple use cases |
| `rnadnavar` | 1.0.0 | 13 | Pipeline for RNA and DNA integrated analysis for somatic mutation detection |
| `rnafusion` | 4.2.0 | 177 | RNA-seq analysis pipeline for detection of gene-fusions |
| `seqsubmit` | 1.0.0 | 22 | nf-core pipeline for data submission to ENA |
| `slamseq` | 1.0.0 | 10 | SLAMSeq processing and analysis pipeline |
| `smartseq2` | dev | 15 | A pipeline for processing single cell RNA-seq data generated with the SmartSeq2 protocol. |
| `sopa` | 1.0.2 | 22 | Nextflow version of Sopa - spatial omics pipeline and analysis |
| `spinningjenny` | dev | 4 | Pipeline for simulating the first industrial revolution using Agent Based Models. |
| `ssds` | dev | 1 | Single-stranded DNA Sequencing (SSDS) nf-core pipeline |
| `stableexpression` | 1.1.0 | 11 | This pipeline is designed to identify the most stable genes in one or more expression datasets (RNA-seq / Micr |
| `stampseq` | dev | 0 | Bioinformatics pipeline for processing Ribo-STAMP single cell and bulk data. |
| `taxmarker` | 1.0.0 | 2 | Identify taxonomically mislabelled sequences |
| `tbanalyzer` | dev | 15 | An nf-core (meta) pipeline for analysis of different members of Mycobacterium tuberculosis complex. |
| `tfactivity` | dev | 12 | Bioinformatics pipeline that makes use of expression and open chromatin data to identify differentially active |
| `troughgraph` | dev | 2 | A quantitative assessment of the underlying permafrost landscapes and, per extension, of the level of permafro |
| `variantcatalogue` | dev | 14 | Pipeline to generate variant catalogues, a list of variants and their frequencies in a population, from whole  |
| `viralintegration` | 0.1.1 | 19 | Analysis pipeline for the identification of viral integration events in genomes using a chimeric read approach |

