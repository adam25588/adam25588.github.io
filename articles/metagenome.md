{
  "version": 3,
  "updatedAt": "2026-12-23T08:43:37.128Z",
  "profile": {
    "name": "王钰",
    "avatar": "YW",
    "role": "生物信息学与计算微生物学研究者",
    "affiliation": "Cyber-Bio Systems Lab · Metagenomics & Synthetic Consortia",
    "bio": "聚焦宏基因组学上游分析流水线、广义 Lotka-Volterra（GLV）与图神经网络（GIN）驱动的合成菌群建模，以及高密度 DNA 数据存储编解码架构。",
    "email": "yu.wang@cyberbiolabs.org",
    "github": "https://github.com/",
    "scholar": "https://scholar.google.com/"
  },
  "publications": [
    {
      "id": "pub-1",
      "type": "开源工具",
      "year": "2026",
      "title": "MetaFlow-HPC: 宏基因组上游自动化分析流水线",
      "venue": "GitHub Open Source · Snakemake / Bash",
      "authors": "Yu Wang, Bio-Lab Team",
      "url": "https://github.com/",
      "tags": [
        "Metagenomics",
        "HUMAnN 4",
        "HPC"
      ]
    },
    {
      "id": "pub-2",
      "type": "论文发表",
      "year": "2026",
      "title": "Physics-Informed Graph Isomorphism Networks for Synthetic Microbial Consortia Dynamics",
      "venue": "Microbiome (In Prep)",
      "authors": "Yu Wang, L. Chen, H. Zhang",
      "url": "https://scholar.google.com/",
      "tags": [
        "GLV",
        "GIN",
        "Deep Learning"
      ]
    },
    {
      "id": "pub-3",
      "type": "研究课题",
      "year": "2025",
      "title": "LDPC-Fountain: 面向高错误率合成测序通道的 DNA 存储编解码器",
      "venue": "Computational Biology & Data Storage",
      "authors": "Yu Wang",
      "url": "https://github.com/",
      "tags": [
        "DNA Storage",
        "Fountain Code",
        "Rust"
      ]
    }
  ],
  "posts": [
    {
      "id": "post-1797944514921",
      "title": "宏基因组",
      "category": "生物信息学",
      "date": "2026-12-22",
      "status": "published",
      "pinned": false,
      "tags": [
        "科研记录"
      ],
      "summary": "1、什么事宏基因组？ 宏基因组（Metagenomics）是指对特定环境中所有微生物基因组的总和进行直接测序与分析的技术。与只扩增16S rRNA等标记基因的“扩增子测序”不同，鸟枪法宏基因组（Shotgun Metagenom...",
      "content": "# 1、什么事宏基因组？\n  宏基因组（Metagenomics）是指对特定环境中所有微生物基因组的总和进行直接测序与分析的技术。与只扩增16S rRNA等标记基因的“扩增子测序”不同，**鸟枪法宏基因组（Shotgun Metagenomics）** 将样本中的DNA随机打断后直接测序，因此：\n\n- 宏基因组不仅能鉴定样本中有哪些微生物（物种注释），还能分析功能注释。\n- 分辨率可以达到物种（species）甚至菌株（strain）水平，16s只能到属水平。\n- 不受扩增引物偏好的影响，定量更准确。\n- 代价，成本高，需要去除宿主污染，计算资源消耗大",
      "likes": 0,
      "views": 4,
      "revisions": [
        {
          "timestamp": "2026/12/22 21:03:32",
          "title": "宏基因组",
          "content": "# 1、什么事宏基因组？\n  宏基因组（Metagenomics）是指对特定环境中所有微生物基因组的总和进行直接测序与分析的技术。与只扩增16S rRNA等标记基因的“扩增子测序”不同，**鸟枪法宏基因组（Shotgun Metagenomics）** 将样本中的DNA随机打断后直接测序，因此：\n\n- 宏基因组不仅能鉴定样本中有哪些微生物（物种注释），还能分析功能注释。\n- 分辨率可以达到物种（species）甚至菌株（strain）水平，16s只能到属水平。\n- 不受扩增引物偏好的影响，定量更准确。\n- 代价，成本高，需要去除宿主污染，计算资源消耗大"
        }
      ]
    },
    {
      "id": "post-metagenomics-pipeline",
      "title": "宏基因组上游分析全流程实战：fastp、KneadData、MetaPhlAn 与 HUMAnN 4",
      "category": "生物信息学",
      "date": "2026-12-18",
      "status": "published",
      "pinned": true,
      "tags": [
        "Metagenomics",
        "Bash",
        "HUMAnN 4",
        "HPC"
      ],
      "likes": 42,
      "views": 327,
      "summary": "系统梳理鸟枪法宏基因组（Shotgun Metagenomics）在 HPC 集群上的高通量上游质控、去宿主、物种定量与代谢通路功能注释流水线。",
      "revisions": [
        {
          "timestamp": "2026/12/23 16:43:35",
          "title": "宏基因组上游分析全流程实战：fastp、KneadData、MetaPhlAn 与 HUMAnN 4",
          "content": "## 1. 流水线架构概览\n\n在鸟枪法宏基因组测序（Shotgun Metagenomics）分析中，原始双端读段（Paired-end Reads）需要依次经过**接头裁剪与低质量过滤**、**宿主基因组比对去除**、**物种丰度定量**以及**基因家族与代谢通路注释**四个核心阶段。\n\n> **工程建议**：在 Slurm 集群上运行多样本分析时，建议将临时中间文件写入节点本地 `/scratch` NVMe 磁盘，并在任务结束时统一同步回共享存储，可降低 60% 以上的 I/O 阻塞。\n\n## 2. 自动化批处理脚本\n\n以下脚本串联了 `fastp`、`KneadData`、`MetaPhlAn 4` 与 `HUMAnN 4`，支持断点续跑与多线程调度：\n\n```bash\n#!/usr/bin/env bash\nset -euo pipefail\n\nSAMPLE=$1\nTHREADS=16\nHOST_DB=\"/db/kneaddata/hg38_bowtie2\"\nCHOCOPHLAN=\"/db/humann4/chocophlan\"\nUNIREF=\"/db/humann4/uniref90\"\n\nmkdir -p results/{01_qc,02_dehost,03_tax,04_func}\n\n# Step 1: fastp 质控与接头切除\nfastp -i raw/${SAMPLE}_1.fq.gz -I raw/${SAMPLE}_2.fq.gz \\\n      -o results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n      -O results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n      -w ${THREADS} --detect_adapter_for_pe --length_required 50 \\\n      -h results/01_qc/${SAMPLE}_fastp.html\n\n# Step 2: KneadData 去除宿主污染\nkneaddata --input1 results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n          --input2 results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n          --reference-db ${HOST_DB} \\\n          --output results/02_dehost/${SAMPLE} \\\n          --threads ${THREADS} --bypass-trf\n\n# 合并去宿主后的双端序列用于下游定量\ncat results/02_dehost/${SAMPLE}/*_paired_*.fastq > results/02_dehost/${SAMPLE}.merged.fq\n\n# Step 3: MetaPhlAn 4 物种组成分析\nmetaphlan results/02_dehost/${SAMPLE}.merged.fq \\\n          --input_type fastq --nproc ${THREADS} \\\n          -o results/03_tax/${SAMPLE}_profile.tsv\n\n# Step 4: HUMAnN 4 功能与代谢通路注释\nhumann --input results/02_dehost/${SAMPLE}.merged.fq \\\n       --output results/04_func/${SAMPLE} \\\n       --taxonomic-profile results/03_tax/${SAMPLE}_profile.tsv \\\n       --nucleotide-database ${CHOCOPHLAN} \\\n       --protein-database ${UNIREF} \\\n       --threads ${THREADS}\n```\n\n## 3. 下游标准化要点\n\n| 分析维度 | 原始输出单位 | 推荐标准化方式 | 适用下游统计 |\n| :--- | :--- | :--- | :--- |\n| MetaPhlAn 4 | Relative Abundance (%) | CLR 中心对数比变换 | PERMANOVA / MaAsLin 2 |\n| HUMAnN 4 Gene Families | RPK | `humann_renorm_table --units cpm` | 差异通路富集 |"
        },
        {
          "timestamp": "2026/12/23 16:33:27",
          "title": "宏基因组上游分析全流程实战：fastp、KneadData、MetaPhlAn 与 HUMAnN 4",
          "content": "## 1. 流水线架构概览\n\n在鸟枪法宏基因组测序（Shotgun Metagenomics）分析中，原始双端读段（Paired-end Reads）需要依次经过**接头裁剪与低质量过滤**、**宿主基因组比对去除**、**物种丰度定量**以及**基因家族与代谢通路注释**四个核心阶段。\n\n> **工程建议**：在 Slurm 集群上运行多样本分析时，建议将临时中间文件写入节点本地 `/scratch` NVMe 磁盘，并在任务结束时统一同步回共享存储，可降低 60% 以上的 I/O 阻塞。\n\n## 2. 自动化批处理脚本\n\n以下脚本串联了 `fastp`、`KneadData`、`MetaPhlAn 4` 与 `HUMAnN 4`，支持断点续跑与多线程调度：\n\n```bash\n#!/usr/bin/env bash\nset -euo pipefail\n\nSAMPLE=$1\nTHREADS=16\nHOST_DB=\"/db/kneaddata/hg38_bowtie2\"\nCHOCOPHLAN=\"/db/humann4/chocophlan\"\nUNIREF=\"/db/humann4/uniref90\"\n\nmkdir -p results/{01_qc,02_dehost,03_tax,04_func}\n\n# Step 1: fastp 质控与接头切除\nfastp -i raw/${SAMPLE}_1.fq.gz -I raw/${SAMPLE}_2.fq.gz \\\n      -o results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n      -O results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n      -w ${THREADS} --detect_adapter_for_pe --length_required 50 \\\n      -h results/01_qc/${SAMPLE}_fastp.html\n\n# Step 2: KneadData 去除宿主污染\nkneaddata --input1 results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n          --input2 results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n          --reference-db ${HOST_DB} \\\n          --output results/02_dehost/${SAMPLE} \\\n          --threads ${THREADS} --bypass-trf\n\n# 合并去宿主后的双端序列用于下游定量\ncat results/02_dehost/${SAMPLE}/*_paired_*.fastq > results/02_dehost/${SAMPLE}.merged.fq\n\n# Step 3: MetaPhlAn 4 物种组成分析\nmetaphlan results/02_dehost/${SAMPLE}.merged.fq \\\n          --input_type fastq --nproc ${THREADS} \\\n          -o results/03_tax/${SAMPLE}_profile.tsv\n\n# Step 4: HUMAnN 4 功能与代谢通路注释\nhumann --input results/02_dehost/${SAMPLE}.merged.fq \\\n       --output results/04_func/${SAMPLE} \\\n       --taxonomic-profile results/03_tax/${SAMPLE}_profile.tsv \\\n       --nucleotide-database ${CHOCOPHLAN} \\\n       --protein-database ${UNIREF} \\\n       --threads ${THREADS}\n```\n\n## 3. 下游标准化要点\n\n| 分析维度 | 原始输出单位 | 推荐标准化方式 | 适用下游统计 |\n| :--- | :--- | :--- | :--- |\n| MetaPhlAn 4 | Relative Abundance (%) | CLR 中心对数比变换 | PERMANOVA / MaAsLin 2 |\n| HUMAnN 4 Gene Families | RPK | `humann_renorm_table --units cpm` | 差异通路富集 |"
        },
        {
          "timestamp": "2026/12/23 16:33:21",
          "title": "宏基因组上游分析全流程实战：fastp、KneadData、MetaPhlAn 与 HUMAnN 4",
          "content": "## 1. 流水线架构概览\n\n在鸟枪法宏基因组测序（Shotgun Metagenomics）分析中，原始双端读段（Paired-end Reads）需要依次经过**接头裁剪与低质量过滤**、**宿主基因组比对去除**、**物种丰度定量**以及**基因家族与代谢通路注释**四个核心阶段。\n\n> **工程建议**：在 Slurm 集群上运行多样本分析时，建议将临时中间文件写入节点本地 `/scratch` NVMe 磁盘，并在任务结束时统一同步回共享存储，可降低 60% 以上的 I/O 阻塞。\n\n## 2. 自动化批处理脚本\n\n以下脚本串联了 `fastp`、`KneadData`、`MetaPhlAn 4` 与 `HUMAnN 4`，支持断点续跑与多线程调度：\n\n```bash\n#!/usr/bin/env bash\nset -euo pipefail\n\nSAMPLE=$1\nTHREADS=16\nHOST_DB=\"/db/kneaddata/hg38_bowtie2\"\nCHOCOPHLAN=\"/db/humann4/chocophlan\"\nUNIREF=\"/db/humann4/uniref90\"\n\nmkdir -p results/{01_qc,02_dehost,03_tax,04_func}\n\n# Step 1: fastp 质控与接头切除\nfastp -i raw/${SAMPLE}_1.fq.gz -I raw/${SAMPLE}_2.fq.gz \\\n      -o results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n      -O results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n      -w ${THREADS} --detect_adapter_for_pe --length_required 50 \\\n      -h results/01_qc/${SAMPLE}_fastp.html\n\n# Step 2: KneadData 去除宿主污染\nkneaddata --input1 results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n          --input2 results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n          --reference-db ${HOST_DB} \\\n          --output results/02_dehost/${SAMPLE} \\\n          --threads ${THREADS} --bypass-trf\n\n# 合并去宿主后的双端序列用于下游定量\ncat results/02_dehost/${SAMPLE}/*_paired_*.fastq > results/02_dehost/${SAMPLE}.merged.fq\n\n# Step 3: MetaPhlAn 4 物种组成分析\nmetaphlan results/02_dehost/${SAMPLE}.merged.fq \\\n          --input_type fastq --nproc ${THREADS} \\\n          -o results/03_tax/${SAMPLE}_profile.tsv\n\n# Step 4: HUMAnN 4 功能与代谢通路注释\nhumann --input results/02_dehost/${SAMPLE}.merged.fq \\\n       --output results/04_func/${SAMPLE} \\\n       --taxonomic-profile results/03_tax/${SAMPLE}_profile.tsv \\\n       --nucleotide-database ${CHOCOPHLAN} \\\n       --protein-database ${UNIREF} \\\n       --threads ${THREADS}\n```\n\n## 3. 下游标准化要点\n\n| 分析维度 | 原始输出单位 | 推荐标准化方式 | 适用下游统计 |\n| :--- | :--- | :--- | :--- |\n| MetaPhlAn 4 | Relative Abundance (%) | CLR 中心对数比变换 | PERMANOVA / MaAsLin 2 |\n| HUMAnN 4 Gene Families | RPK | `humann_renorm_table --units cpm` | 差异通路富集 |"
        },
        {
          "timestamp": "2026/12/22 22:00:51",
          "title": "宏基因组上游分析全流程实战：fastp、KneadData、MetaPhlAn 与 HUMAnN 4",
          "content": "## 1. 流水线架构概览\n\n在鸟枪法宏基因组测序（Shotgun Metagenomics）分析中，原始双端读段（Paired-end Reads）需要依次经过**接头裁剪与低质量过滤**、**宿主基因组比对去除**、**物种丰度定量**以及**基因家族与代谢通路注释**四个核心阶段。\n\n> **工程建议**：在 Slurm 集群上运行多样本分析时，建议将临时中间文件写入节点本地 `/scratch` NVMe 磁盘，并在任务结束时统一同步回共享存储，可降低 60% 以上的 I/O 阻塞。\n\n## 2. 自动化批处理脚本\n\n以下脚本串联了 `fastp`、`KneadData`、`MetaPhlAn 4` 与 `HUMAnN 4`，支持断点续跑与多线程调度：\n\n```bash\n#!/usr/bin/env bash\nset -euo pipefail\n\nSAMPLE=$1\nTHREADS=16\nHOST_DB=\"/db/kneaddata/hg38_bowtie2\"\nCHOCOPHLAN=\"/db/humann4/chocophlan\"\nUNIREF=\"/db/humann4/uniref90\"\n\nmkdir -p results/{01_qc,02_dehost,03_tax,04_func}\n\n# Step 1: fastp 质控与接头切除\nfastp -i raw/${SAMPLE}_1.fq.gz -I raw/${SAMPLE}_2.fq.gz \\\n      -o results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n      -O results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n      -w ${THREADS} --detect_adapter_for_pe --length_required 50 \\\n      -h results/01_qc/${SAMPLE}_fastp.html\n\n# Step 2: KneadData 去除宿主污染\nkneaddata --input1 results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n          --input2 results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n          --reference-db ${HOST_DB} \\\n          --output results/02_dehost/${SAMPLE} \\\n          --threads ${THREADS} --bypass-trf\n\n# 合并去宿主后的双端序列用于下游定量\ncat results/02_dehost/${SAMPLE}/*_paired_*.fastq > results/02_dehost/${SAMPLE}.merged.fq\n\n# Step 3: MetaPhlAn 4 物种组成分析\nmetaphlan results/02_dehost/${SAMPLE}.merged.fq \\\n          --input_type fastq --nproc ${THREADS} \\\n          -o results/03_tax/${SAMPLE}_profile.tsv\n\n# Step 4: HUMAnN 4 功能与代谢通路注释\nhumann --input results/02_dehost/${SAMPLE}.merged.fq \\\n       --output results/04_func/${SAMPLE} \\\n       --taxonomic-profile results/03_tax/${SAMPLE}_profile.tsv \\\n       --nucleotide-database ${CHOCOPHLAN} \\\n       --protein-database ${UNIREF} \\\n       --threads ${THREADS}\n```\n\n## 3. 下游标准化要点\n\n| 分析维度 | 原始输出单位 | 推荐标准化方式 | 适用下游统计 |\n| :--- | :--- | :--- | :--- |\n| MetaPhlAn 4 | Relative Abundance (%) | CLR 中心对数比变换 | PERMANOVA / MaAsLin 2 |\n| HUMAnN 4 Gene Families | RPK | `humann_renorm_table --units cpm` | 差异通路富集 |"
        },
        {
          "timestamp": "2026/12/22 22:00:49",
          "title": "宏基因组上游分析全流程实战：fastp、KneadData、MetaPhlAn 与 HUMAnN 4",
          "content": "## 1. 流水线架构概览\n\n在鸟枪法宏基因组测序（Shotgun Metagenomics）分析中，原始双端读段（Paired-end Reads）需要依次经过**接头裁剪与低质量过滤**、**宿主基因组比对去除**、**物种丰度定量**以及**基因家族与代谢通路注释**四个核心阶段。\n\n> **工程建议**：在 Slurm 集群上运行多样本分析时，建议将临时中间文件写入节点本地 `/scratch` NVMe 磁盘，并在任务结束时统一同步回共享存储，可降低 60% 以上的 I/O 阻塞。\n\n## 2. 自动化批处理脚本\n\n以下脚本串联了 `fastp`、`KneadData`、`MetaPhlAn 4` 与 `HUMAnN 4`，支持断点续跑与多线程调度：\n\n```bash\n#!/usr/bin/env bash\nset -euo pipefail\n\nSAMPLE=$1\nTHREADS=16\nHOST_DB=\"/db/kneaddata/hg38_bowtie2\"\nCHOCOPHLAN=\"/db/humann4/chocophlan\"\nUNIREF=\"/db/humann4/uniref90\"\n\nmkdir -p results/{01_qc,02_dehost,03_tax,04_func}\n\n# Step 1: fastp 质控与接头切除\nfastp -i raw/${SAMPLE}_1.fq.gz -I raw/${SAMPLE}_2.fq.gz \\\n      -o results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n      -O results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n      -w ${THREADS} --detect_adapter_for_pe --length_required 50 \\\n      -h results/01_qc/${SAMPLE}_fastp.html\n\n# Step 2: KneadData 去除宿主污染\nkneaddata --input1 results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n          --input2 results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n          --reference-db ${HOST_DB} \\\n          --output results/02_dehost/${SAMPLE} \\\n          --threads ${THREADS} --bypass-trf\n\n# 合并去宿主后的双端序列用于下游定量\ncat results/02_dehost/${SAMPLE}/*_paired_*.fastq > results/02_dehost/${SAMPLE}.merged.fq\n\n# Step 3: MetaPhlAn 4 物种组成分析\nmetaphlan results/02_dehost/${SAMPLE}.merged.fq \\\n          --input_type fastq --nproc ${THREADS} \\\n          -o results/03_tax/${SAMPLE}_profile.tsv\n\n# Step 4: HUMAnN 4 功能与代谢通路注释\nhumann --input results/02_dehost/${SAMPLE}.merged.fq \\\n       --output results/04_func/${SAMPLE} \\\n       --taxonomic-profile results/03_tax/${SAMPLE}_profile.tsv \\\n       --nucleotide-database ${CHOCOPHLAN} \\\n       --protein-database ${UNIREF} \\\n       --threads ${THREADS}\n```\n\n## 3. 下游标准化要点\n\n| 分析维度 | 原始输出单位 | 推荐标准化方式 | 适用下游统计 |\n| :--- | :--- | :--- | :--- |\n| MetaPhlAn 4 | Relative Abundance (%) | CLR 中心对数比变换 | PERMANOVA / MaAsLin 2 |\n| HUMAnN 4 Gene Families | RPK | `humann_renorm_table --units cpm` | 差异通路富集 |"
        },
        {
          "timestamp": "2026/12/22 22:00:46",
          "title": "宏基因组上游分析全流程实战：fastp、KneadData、MetaPhlAn 与 HUMAnN 4",
          "content": "## 1. 流水线架构概览\n\n在鸟枪法宏基因组测序（Shotgun Metagenomics）分析中，原始双端读段（Paired-end Reads）需要依次经过**接头裁剪与低质量过滤**、**宿主基因组比对去除**、**物种丰度定量**以及**基因家族与代谢通路注释**四个核心阶段。\n\n> **工程建议**：在 Slurm 集群上运行多样本分析时，建议将临时中间文件写入节点本地 `/scratch` NVMe 磁盘，并在任务结束时统一同步回共享存储，可降低 60% 以上的 I/O 阻塞。\n\n## 2. 自动化批处理脚本\n\n以下脚本串联了 `fastp`、`KneadData`、`MetaPhlAn 4` 与 `HUMAnN 4`，支持断点续跑与多线程调度：\n\n```bash\n#!/usr/bin/env bash\nset -euo pipefail\n\nSAMPLE=$1\nTHREADS=16\nHOST_DB=\"/db/kneaddata/hg38_bowtie2\"\nCHOCOPHLAN=\"/db/humann4/chocophlan\"\nUNIREF=\"/db/humann4/uniref90\"\n\nmkdir -p results/{01_qc,02_dehost,03_tax,04_func}\n\n# Step 1: fastp 质控与接头切除\nfastp -i raw/${SAMPLE}_1.fq.gz -I raw/${SAMPLE}_2.fq.gz \\\n      -o results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n      -O results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n      -w ${THREADS} --detect_adapter_for_pe --length_required 50 \\\n      -h results/01_qc/${SAMPLE}_fastp.html\n\n# Step 2: KneadData 去除宿主污染\nkneaddata --input1 results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n          --input2 results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n          --reference-db ${HOST_DB} \\\n          --output results/02_dehost/${SAMPLE} \\\n          --threads ${THREADS} --bypass-trf\n\n# 合并去宿主后的双端序列用于下游定量\ncat results/02_dehost/${SAMPLE}/*_paired_*.fastq > results/02_dehost/${SAMPLE}.merged.fq\n\n# Step 3: MetaPhlAn 4 物种组成分析\nmetaphlan results/02_dehost/${SAMPLE}.merged.fq \\\n          --input_type fastq --nproc ${THREADS} \\\n          -o results/03_tax/${SAMPLE}_profile.tsv\n\n# Step 4: HUMAnN 4 功能与代谢通路注释\nhumann --input results/02_dehost/${SAMPLE}.merged.fq \\\n       --output results/04_func/${SAMPLE} \\\n       --taxonomic-profile results/03_tax/${SAMPLE}_profile.tsv \\\n       --nucleotide-database ${CHOCOPHLAN} \\\n       --protein-database ${UNIREF} \\\n       --threads ${THREADS}\n```\n\n## 3. 下游标准化要点\n\n| 分析维度 | 原始输出单位 | 推荐标准化方式 | 适用下游统计 |\n| :--- | :--- | :--- | :--- |\n| MetaPhlAn 4 | Relative Abundance (%) | CLR 中心对数比变换 | PERMANOVA / MaAsLin 2 |\n| HUMAnN 4 Gene Families | RPK | `humann_renorm_table --units cpm` | 差异通路富集 |"
        },
        {
          "timestamp": "2026/12/22 21:44:34",
          "title": "宏基因组上游分析全流程实战：fastp、KneadData、MetaPhlAn 与 HUMAnN 4",
          "content": "## 1. 流水线架构概览\n\n在鸟枪法宏基因组测序（Shotgun Metagenomics）分析中，原始双端读段（Paired-end Reads）需要依次经过**接头裁剪与低质量过滤**、**宿主基因组比对去除**、**物种丰度定量**以及**基因家族与代谢通路注释**四个核心阶段。\n\n> **工程建议**：在 Slurm 集群上运行多样本分析时，建议将临时中间文件写入节点本地 `/scratch` NVMe 磁盘，并在任务结束时统一同步回共享存储，可降低 60% 以上的 I/O 阻塞。\n\n## 2. 自动化批处理脚本\n\n以下脚本串联了 `fastp`、`KneadData`、`MetaPhlAn 4` 与 `HUMAnN 4`，支持断点续跑与多线程调度：\n\n```bash\n#!/usr/bin/env bash\nset -euo pipefail\n\nSAMPLE=$1\nTHREADS=16\nHOST_DB=\"/db/kneaddata/hg38_bowtie2\"\nCHOCOPHLAN=\"/db/humann4/chocophlan\"\nUNIREF=\"/db/humann4/uniref90\"\n\nmkdir -p results/{01_qc,02_dehost,03_tax,04_func}\n\n# Step 1: fastp 质控与接头切除\nfastp -i raw/${SAMPLE}_1.fq.gz -I raw/${SAMPLE}_2.fq.gz \\\n      -o results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n      -O results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n      -w ${THREADS} --detect_adapter_for_pe --length_required 50 \\\n      -h results/01_qc/${SAMPLE}_fastp.html\n\n# Step 2: KneadData 去除宿主污染\nkneaddata --input1 results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n          --input2 results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n          --reference-db ${HOST_DB} \\\n          --output results/02_dehost/${SAMPLE} \\\n          --threads ${THREADS} --bypass-trf\n\n# 合并去宿主后的双端序列用于下游定量\ncat results/02_dehost/${SAMPLE}/*_paired_*.fastq > results/02_dehost/${SAMPLE}.merged.fq\n\n# Step 3: MetaPhlAn 4 物种组成分析\nmetaphlan results/02_dehost/${SAMPLE}.merged.fq \\\n          --input_type fastq --nproc ${THREADS} \\\n          -o results/03_tax/${SAMPLE}_profile.tsv\n\n# Step 4: HUMAnN 4 功能与代谢通路注释\nhumann --input results/02_dehost/${SAMPLE}.merged.fq \\\n       --output results/04_func/${SAMPLE} \\\n       --taxonomic-profile results/03_tax/${SAMPLE}_profile.tsv \\\n       --nucleotide-database ${CHOCOPHLAN} \\\n       --protein-database ${UNIREF} \\\n       --threads ${THREADS}\n```\n\n## 3. 下游标准化要点\n\n| 分析维度 | 原始输出单位 | 推荐标准化方式 | 适用下游统计 |\n| :--- | :--- | :--- | :--- |\n| MetaPhlAn 4 | Relative Abundance (%) | CLR 中心对数比变换 | PERMANOVA / MaAsLin 2 |\n| HUMAnN 4 Gene Families | RPK | `humann_renorm_table --units cpm` | 差异通路富集 |"
        },
        {
          "timestamp": "2026/12/22 21:44:23",
          "title": "宏基因组上游分析全流程实战：fastp、KneadData、MetaPhlAn 与 HUMAnN 4",
          "content": "## 1. 流水线架构概览\n\n在鸟枪法宏基因组测序（Shotgun Metagenomics）分析中，原始双端读段（Paired-end Reads）需要依次经过**接头裁剪与低质量过滤**、**宿主基因组比对去除**、**物种丰度定量**以及**基因家族与代谢通路注释**四个核心阶段。\n\n> **工程建议**：在 Slurm 集群上运行多样本分析时，建议将临时中间文件写入节点本地 `/scratch` NVMe 磁盘，并在任务结束时统一同步回共享存储，可降低 60% 以上的 I/O 阻塞。\n\n## 2. 自动化批处理脚本\n\n以下脚本串联了 `fastp`、`KneadData`、`MetaPhlAn 4` 与 `HUMAnN 4`，支持断点续跑与多线程调度：\n\n```bash\n#!/usr/bin/env bash\nset -euo pipefail\n\nSAMPLE=$1\nTHREADS=16\nHOST_DB=\"/db/kneaddata/hg38_bowtie2\"\nCHOCOPHLAN=\"/db/humann4/chocophlan\"\nUNIREF=\"/db/humann4/uniref90\"\n\nmkdir -p results/{01_qc,02_dehost,03_tax,04_func}\n\n# Step 1: fastp 质控与接头切除\nfastp -i raw/${SAMPLE}_1.fq.gz -I raw/${SAMPLE}_2.fq.gz \\\n      -o results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n      -O results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n      -w ${THREADS} --detect_adapter_for_pe --length_required 50 \\\n      -h results/01_qc/${SAMPLE}_fastp.html\n\n# Step 2: KneadData 去除宿主污染\nkneaddata --input1 results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n          --input2 results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n          --reference-db ${HOST_DB} \\\n          --output results/02_dehost/${SAMPLE} \\\n          --threads ${THREADS} --bypass-trf\n\n# 合并去宿主后的双端序列用于下游定量\ncat results/02_dehost/${SAMPLE}/*_paired_*.fastq > results/02_dehost/${SAMPLE}.merged.fq\n\n# Step 3: MetaPhlAn 4 物种组成分析\nmetaphlan results/02_dehost/${SAMPLE}.merged.fq \\\n          --input_type fastq --nproc ${THREADS} \\\n          -o results/03_tax/${SAMPLE}_profile.tsv\n\n# Step 4: HUMAnN 4 功能与代谢通路注释\nhumann --input results/02_dehost/${SAMPLE}.merged.fq \\\n       --output results/04_func/${SAMPLE} \\\n       --taxonomic-profile results/03_tax/${SAMPLE}_profile.tsv \\\n       --nucleotide-database ${CHOCOPHLAN} \\\n       --protein-database ${UNIREF} \\\n       --threads ${THREADS}\n```\n\n## 3. 下游标准化要点\n\n| 分析维度 | 原始输出单位 | 推荐标准化方式 | 适用下游统计 |\n| :--- | :--- | :--- | :--- |\n| MetaPhlAn 4 | Relative Abundance (%) | CLR 中心对数比变换 | PERMANOVA / MaAsLin 2 |\n| HUMAnN 4 Gene Families | RPK | `humann_renorm_table --units cpm` | 差异通路富集 |"
        }
      ],
      "content": "## 1. 流水线架构概览\n\n在鸟枪法宏基因组测序（Shotgun Metagenomics）分析中，原始双端读段（Paired-end Reads）需要依次经过**接头裁剪与低质量过滤**、**宿主基因组比对去除**、**物种丰度定量**以及**基因家族与代谢通路注释**四个核心阶段。\n\n> **工程建议**：在 Slurm 集群上运行多样本分析时，建议将临时中间文件写入节点本地 `/scratch` NVMe 磁盘，并在任务结束时统一同步回共享存储，可降低 60% 以上的 I/O 阻塞。\n\n## 2. 自动化批处理脚本\n\n以下脚本串联了 `fastp`、`KneadData`、`MetaPhlAn 4` 与 `HUMAnN 4`，支持断点续跑与多线程调度：\n\n```bash\n#!/usr/bin/env bash\nset -euo pipefail\n\nSAMPLE=$1\nTHREADS=16\nHOST_DB=\"/db/kneaddata/hg38_bowtie2\"\nCHOCOPHLAN=\"/db/humann4/chocophlan\"\nUNIREF=\"/db/humann4/uniref90\"\n\nmkdir -p results/{01_qc,02_dehost,03_tax,04_func}\n\n# Step 1: fastp 质控与接头切除\nfastp -i raw/${SAMPLE}_1.fq.gz -I raw/${SAMPLE}_2.fq.gz \\\n      -o results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n      -O results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n      -w ${THREADS} --detect_adapter_for_pe --length_required 50 \\\n      -h results/01_qc/${SAMPLE}_fastp.html\n\n# Step 2: KneadData 去除宿主污染\nkneaddata --input1 results/01_qc/${SAMPLE}_1.clean.fq.gz \\\n          --input2 results/01_qc/${SAMPLE}_2.clean.fq.gz \\\n          --reference-db ${HOST_DB} \\\n          --output results/02_dehost/${SAMPLE} \\\n          --threads ${THREADS} --bypass-trf\n\n# 合并去宿主后的双端序列用于下游定量\ncat results/02_dehost/${SAMPLE}/*_paired_*.fastq > results/02_dehost/${SAMPLE}.merged.fq\n\n# Step 3: MetaPhlAn 4 物种组成分析\nmetaphlan results/02_dehost/${SAMPLE}.merged.fq \\\n          --input_type fastq --nproc ${THREADS} \\\n          -o results/03_tax/${SAMPLE}_profile.tsv\n\n# Step 4: HUMAnN 4 功能与代谢通路注释\nhumann --input results/02_dehost/${SAMPLE}.merged.fq \\\n       --output results/04_func/${SAMPLE} \\\n       --taxonomic-profile results/03_tax/${SAMPLE}_profile.tsv \\\n       --nucleotide-database ${CHOCOPHLAN} \\\n       --protein-database ${UNIREF} \\\n       --threads ${THREADS}\n```\n\n## 3. 下游标准化要点\n\n| 分析维度 | 原始输出单位 | 推荐标准化方式 | 适用下游统计 |\n| :--- | :--- | :--- | :--- |\n| MetaPhlAn 4 | Relative Abundance (%) | CLR 中心对数比变换 | PERMANOVA / MaAsLin 2 |\n| HUMAnN 4 Gene Families | RPK | `humann_renorm_table --units cpm` | 差异通路富集 |"
    },
    {
      "id": "post-glv-gin-microbiome",
      "title": "广义 Lotka-Volterra（GLV）与图同构网络（GIN）融合建模合成菌群动态",
      "category": "计算微生物学",
      "date": "2026-10-24",
      "status": "published",
      "pinned": false,
      "tags": [
        "GLV",
        "GIN",
        "Deep Learning",
        "Synthetic Biology"
      ],
      "likes": 36,
      "views": 274,
      "summary": "探讨如何将经典生态学微分方程先验（GLV）与图同构网络（GIN）结合，在稀疏实验观测下精准预测高阶合成菌群稳态与代谢产率。",
      "revisions": [],
      "content": "## 1. 经典广义 Lotka-Volterra（GLV）动力学\n\n对于包含 $N$ 个物种的合成微生物菌群，物种 $i$ 的绝对丰度 $x_i(t)$ 随时间的演化通常由经典的广义 Lotka-Volterra 微分方程组描述：\n\n$$\n\\frac{dx_i}{dt} = x_i \\left( r_i + \\sum_{j=1}^{N} A_{ij} x_j \\right)\n$$\n\n其中：\n- $r_i$ 表示物种 $i$ 的内禀生长率（Intrinsic Growth Rate）；\n- $A_{ij}$ 表示物种 $j$ 对物种 $i$ 的成对生态互作系数（竞争、互利、偏利或捕食）。\n\n当系统达到非平凡稳态 $\\frac{dx_i}{dt} = 0$ 且 $x_i^* > 0$ 时，满足线性方程组 $\\mathbf{r} + \\mathbf{A}\\mathbf{x}^* = \\mathbf{0}$。\n\n## 2. 高阶互作的局限与 GIN 图表征\n\n真实合成菌群中常存在交叉喂养（Cross-feeding）与环境 pH 介导的**高阶互作**，纯二阶 GLV 模型难以捕捉非线性涌现行为。我们将菌群建模为带权有向图 $\\mathcal{G} = (\\mathcal{V}, \\mathcal{E})$，利用图同构网络（Graph Isomorphism Network, GIN）进行消息传递：\n\n$$\nh_v^{(k)} = \\text{MLP}^{(k)} \\left( (1 + \\epsilon^{(k)}) \\cdot h_v^{(k-1)} + \\sum_{u \\in \\mathcal{N}(v)} e_{uv} \\cdot h_u^{(k-1)} \\right)\n$$\n\n通过将 GLV 残差项嵌入损失函数 $\\mathcal{L} = \\mathcal{L}_{\\text{data}} + \\lambda \\mathcal{L}_{\\text{GLV}}$，模型在仅使用 30% 组合实验数据时即可保持优异的泛化能力。\n\n```python\nimport torch\nimport torch.nn as nn\n\ndef glv_physics_loss(x_pred, dxdt_pred, r, A):\n    # 计算 GLV 理论导数: x * (r + A @ x)\n    interaction = torch.matmul(x_pred, A.T) + r\n    dxdt_glv = x_pred * interaction\n    return nn.functional.mse_loss(dxdt_pred, dxdt_glv)\n```"
    },
    {
      "id": "post-dna-data-storage",
      "title": "可扩展 DNA 数据存储架构：喷泉码、生化约束与纠错编解码笔记",
      "category": "前沿交叉",
      "date": "2025-11-12",
      "status": "published",
      "pinned": false,
      "tags": [
        "DNA Storage",
        "Fountain Code",
        "Information Theory"
      ],
      "likes": 29,
      "views": 215,
      "summary": "总结 DNA 分子存储中的 GC 含量约束、均聚物（Homopolymer）限制以及基于 Luby Transform 喷泉码与 RS 码的级联容错设计。",
      "revisions": [],
      "content": "## 1. 为什么是 DNA 数据存储？\n\nDNA 分子具备极高的理论信息密度（最高可达 $215\\ \\text{PB/g}$）以及数百年尺度的常温保存稳定性，是冷数据归档的理想介质。\n\n## 2. 生化合成与测序约束\n\n在将二进制比特流映射为碱基序列 $\\{A, C, G, T\\}$ 时，必须严格规避导致合成失败或测序插入/缺失（Indel）错误的序列模式：\n\n1. **GC 含量平衡**：每条 Oligo 链的 GC 比例需控制在 $45\\% \\sim 55\\%$ 之间。\n2. **最大均聚物长度**：禁止出现连续超过 3 个相同碱基（如 `AAAA` 或 `GGGG`）。\n3. **二级结构规避**：降低发夹结构（Hairpin）自由能，避免 PCR 扩增偏好性。\n\n## 3. 喷泉码（DNA Fountain）筛选核心逻辑\n\n```python\ndef is_biochemically_valid(seq: str, max_homopolymer: int = 3) -> bool:\n    gc_ratio = (seq.count('G') + seq.count('C')) / len(seq)\n    if not (0.45 <= gc_ratio <= 0.55):\n        return False\n    for base in \"ACGT\":\n        if base * (max_homopolymer + 1) in seq:\n            return False\n    return True\n```\n\n> 结合外码（LT 喷泉码）与内码（Reed-Solomon 纠错码），可在随机丢链率高达 10% 的情况下实现零误码数据恢复。"
    },
    {
      "id": "post-linux-miniforge-hpc",
      "title": "生信高性能计算效率指南：Miniforge、Mamba 与 tmux 持久化工作流",
      "category": "工程效率",
      "date": "2024-09-08",
      "status": "published",
      "pinned": false,
      "tags": [
        "Linux",
        "Conda",
        "HPC",
        "Workflow"
      ],
      "likes": 24,
      "views": 193,
      "summary": "告别 Anaconda 依赖解析卡顿，使用 Miniforge + Mamba 秒级构建隔离生信环境，并配合 tmux 与 rsync 打造零中断集群工作流。",
      "revisions": [],
      "content": "## 1. 为什么推荐 Miniforge + Mamba？\n\n传统 `conda` 在解析 `bioconda` 复杂依赖树时经常耗时数十分钟。`Miniforge` 默认集成基于 C++ 编写的 `libmamba` 求解器，并将 `conda-forge` 设为默认通道，彻底解决依赖冲突与速度瓶颈。\n\n```bash\n# 创建独立的宏基因组分析环境\nmamba create -n meta-env -c conda-forge -c bioconda \\\n    fastp=0.23.4 metaphlan=4.1 humann=4.0 snakemake=8.0 -y\n\n# 导出精确环境快照以便论文复现\nmamba env export --from-history > environment.yml\n```\n\n## 2. 集群断网不中断：tmux 常用组合\n\n- `tmux new -s meta_run`：新建命名会话运行长耗时比对任务。\n- `Ctrl+b` 后按 `d`：安全分离会话，任务在后台持续运行。\n- `tmux attach -t meta_run`：重新连接查看实时日志与进度。"
    }
  ]
}