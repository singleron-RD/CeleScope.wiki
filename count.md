count这一步骤根据barcode-UMI曲线区分细胞和背景，生成表达矩阵。

## 输入参数

`--outdir` 输出文件路径，必需参数。  

`--sample` 样本名称，必需参数。 

`--assay` 分析方法，必需参数。 

`--bam` featureCounts生成的bam路径，必须参数。

`--genomeDir` 基因组目录路径，需要包含fasta, gtf, refFlat文件, 必需参数。

`--cells` 期望细胞数，在这一数值±10% 范围内选择斜率最大的点来判定UMI阈值，参见`celescope.tools.count.barcode_filter_with_magnitud`。

`--rescue` 根据barcode-UMI曲线的拐点来判定细胞, 参见`celescope.tools.count.rescue_cells`。

## 输出结果
输出结果在05.count目录中

`{sample}_all_matrix` 所有检测到的barcode的表达矩阵。

`{sample}_matrix_10X` 被判定为细胞的barcode的表达矩阵， 可以调用`Seurat::Read10X`函数读入。

`{sample}_matrix.tsv.gz` 被判定为细胞的barcode的表达矩阵，tab分隔。

`{sample}_count_detail.txt.gz` 共四列，分别为：barcode, gene ID, UMI序列，read_count。

`{sample}_counts.txt` 共六列，分别为：  
`Barcode` barcode序列   
`readcount` 该barcode检测到的reads数  
`UMI2` 该barcode检测到的，reads>=2的UMI的reads数总和  
`UMI` 该barcode检测到的UMI数  
`geneID` 该barcode检测到的基因数  
`mark` UB：背景 CB：细胞

`{sample}_downsample.txt` 共三列，分别为：  
`percent` 抽样reads百分比  
`median_geneNum` median 基因数  
`saturation` 饱和度  

`barcode_filter_magnitude.pdf` barcode-UMI 曲线。

`stat.txt` 指标信息，详见报告解读。


## 报告解读
- Estimated Number of Cells : the number of barcodes considered as cell-associated.

- Fraction Reads in Cells : the fraction of uniquely-mapped-to-transcriptome reads with cell-associated barcodes.

- Mean Reads per Cell : the number of valid reads divided by the estimated number of cells.

- Median UMI per Cell : the median number of UMI counts per cell-associated barcode.

- Total Genes : the number of genes with at least one UMI count in any cell.

- Median Genes per Cell : the median number of genes detected per cell-associated barcode.

- Saturation : the fraction of UMI originating from an already-observed UMI.
