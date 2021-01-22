进行cell calling和clonetypes统计。


## 输入参数

`--outdir` 输出文件路径，必需参数。  

`--sample` 样本名称，必需参数。 

`--assay` 分析方法，必需参数。 

`--UMI_count_filter1_file` mapping_vdj生成的`{sample}_UMI_count_filtered1.tsv`，必需参数。

`--type` TCR or BCR, 必需参数。

`--match_dir` CeleScope转录组运行路径。

`--UMI_min` UMI>=UMI_min的barcode被认为是cell barcode，默认='auto'，即自动判定。

`--iUMI` 对于每个(barcode, chain）组合，只有UMI>=iUMI才被认为是confident。  


## 输出结果
输出结果在04.count_vdj目录中。

参见[Single cell VDJ 输出文件](https://github.com/singleron-RD/CeleScope/wiki/Single-cell-VDJ-%E8%BE%93%E5%87%BA%E6%96%87%E4%BB%B6)

## 报告解读
- Estimated Number of cells : number of barcodes considered as cell-associated.

- Median UMIs per Cell : median number of UMI mapped to each chain per cell.

- Cell with Heavy and Light Chain : cells with as least 5 UMI mapped to each chain.

- Cell with Barcode Match : cells with barcode matched with scRNA-seq library.

- Cell with barcode Match, Heavy and Light chain : cell with matched barcode and with as least 5 UMI mapped to each chain.