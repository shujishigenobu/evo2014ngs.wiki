# RNA-seq pipeline

de novo assembly and differential expression analysis

updated: August 22, 2014

Copyright: Shuji Shigenobu <shige@nibb.ac.jp> (NIBB)

## Pipeline overview

transcript base のRNA-seq解析の基本的なパイプラインを学ぶ。イルミナMiSeqのショートリードを用いて、de novo RNA-seq アセンブリと得られたコンティグの簡易アノテーション、発現量推定と発現比較解析までのプロトコルを具体的なスクリプトやコマンドを追って説明する。

実験デザイン：シロイヌナズナ _Arabidopsis thaliana_ を明条件(L)と暗条件(D)で育て、それぞれ3個体からRNAを抽出して (three biological replicates)、illumina TruSeq kitでRNA-seqライブラリを作製し、イルミナシーケンサーMiSeqでシーケンスした(片側76base シーケンス)。明暗 (L vs D) の条件の差で発現の異なる遺伝子を同定したい。

モデル植物シロイヌナズナはゲノムシーケンスは既知だが、ここではあえてゲノム情報は使わず、de novo RNA-seqのアプローチで解析する。

```
[Strategy]
1. de novo assembly to build transcriptome reference
   tool: Trinity

2. mapping reads to transcriptome reference
   tool: bowtie2
   
3. abundance estimation
   tool: eXpress

4. differential expression analysis
   tool: edgeR

5. annotation of reference sequences
   tool: blastx
```

## Setup

### Software

### Data set

Download sequence and other files from NIBB website (http://133.48.62.157/download/evol2014/evo2014ngs.tgz)

```bash
$ wget http://133.48.62.157/download/evol2014/evo2014ngs.tgz
```
Unpack the file:

```bash
$ tar xzvf evo2014ngs.tgz
```

This should generate the following files:

```
download/evo2014ngs/
|-- Data
|   `-- Trinity.fasta
|-- IlluminaReads
|   |-- D1_R1.fastq
|   |-- D2_R1.fastq
|   |-- D3_R1.fastq
|   |-- L1_R1.fastq
|   |-- L2_R1.fastq
|   `-- L3_R1.fastq
|-- Scripts
|   `-- merge_express_results.rb
`-- TAIR
```

## de novo RNA-seq assembly using Trinity

skip

Result: `Trinity.fasta`

### Quality assessment

Trinityソフトウェアに含まれる　`TrinityStats.pl` でassembly statisticsをチェック。

```bash
$TRINITY_HOME/util/TrinityStats.pl Trinity.fasta
```

## Mapping Illumina Reads to Trinity contigs using bowtie2

bowtie2 を使ってリードをTrinity.fasta にマッピングする。

### Build bowtie2 index

まず、reference (Trinity.fasta) をindexing.この作業は一度やればよい。

```bash
$ bowtie2-build Trinity.fasta Trinity.fasta
```

### Mapping

```bash
$ bowtie2 -x Trinity.fasta -U Reads/D1_R1.fastq -p 8 -a -S D1_R1.sam
```
