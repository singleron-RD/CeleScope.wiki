CeleScope调用[Seurat v2](https://satijalab.org/seurat/v2.4/pbmc3k_tutorial.html)将细胞聚类，并计算每个cluster的marker gene。

## 输入参数

`--outdir` 输出文件路径，必需参数。  

`--sample` 样本名称，必需参数。 

`--assay` 分析方法，必需参数。

`--matrix_file` count生成的`{sample}_matrix.tsv.gz`，必需参数。

`--save_rds` 加入这一参数，将Seurat对象保存为rds文件。

`--type_marker_tsv` 参见[细胞类型注释](https://github.com/singleron-RD/CeleScope/wiki/%E7%BB%86%E8%83%9E%E7%B1%BB%E5%9E%8B%E6%B3%A8%E9%87%8A)。


## 输出结果

结果输出在06.analysis目录中。

`markers.tsv` 每个cluster的marker gene。

`tsne_coord.tsv` tSNE坐标和分群信息。

`stat.txt` 线粒体基因含量指标信息。

## 报告解读

- Top Marker Genes by Cluster : differential expression analysis based on the non-parameteric Wilcoxon rank sum test.

- avg_logFC : log fold-change of the average expression between the cluster and the rest of the sample.

- pct.1 : The percentage of cells where the gene is detected in the cluster.

- pct.2 : The percentage of cells where the gene is detected in the rest of the sample.

- p_val_adj : Adjusted p-value, based on bonferroni correction using all genes in the dataset.
