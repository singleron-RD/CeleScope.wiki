CeleScope调用[FeatureCounts](http://bioinf.wehi.edu.au/featureCounts/)将比对到基因组上的数据定位到基因上。 

## 输入参数
    
`--outdir` 输出文件路径，必需参数。  

`--sample` 样本名称，必需参数。 

`--assay` 分析方法，必需参数。 

`--genomeDir` 基因组目录路径，需要包含fasta, gtf, refFlat文件, 必需参数。

`--gtf_type` 默认为"exon"; 单核转录组改为"gene"。

`--thread` 运行线程数，默认值为1。

`--input` bam文件路径。


## 输出结果

输出结果在04.featureCounts目录中。

`{sample}` 
> Numbers of reads assigned to features (or meta-features)

`{sample}_summary`
> Stat info for the overall summrization results, including number of successfully assigned reads and number of reads that failed to be assigned due to various reasons (these reasons are included in the stat info).

`{sample}_Aligned.sortedByCoord.out.bam.featureCounts.bam` featureCounts的输出bam, sort by coordinates；Software Version>=1.1.8的bam包含以下tag:  
`CB` cell barcode  
`UB` UMI  
`GN` gene name  
`GX` gene id  

`{sample}_name_sorted.bam` featureCounts的输出bam, sort by read name。

`stat.txt` 指标信息，详见报告解读。


## 报告解读

- Assigned : reads that can be successfully assigned without ambiguity.

- Unassigned_NoFeatures : alignments that do not overlap any feature.

- Unassigned_Ambiguity : alignments that overlap two or more features.