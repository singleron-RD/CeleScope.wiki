## HTML Report
![](https://github.com/singleron-RD/Data/blob/main/Images/html_report1.jpg)
HTML报告展示了每一步分析的指标，点击'?'可以看到每个指标的具体含义

## 表达矩阵
表达矩阵在{sample}/05.count目录下：  
- {sample}_matrix.tsv.gz：tab分隔的表达矩阵，行名是HGNC gene symbol, 列名是cell barcode。
- {sample}_matrix_10X：10X格式的表达矩阵，可以用Seurat的Read10X函数读入。
```
Read10X({sample}_matrix_10X, gene.column=1) # Ensembl gene id
Read10X({sample}_matrix_10X, gene.column=2) # HGNC gene symbol
```