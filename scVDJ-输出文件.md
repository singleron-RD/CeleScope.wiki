{sample}/04.count_vdj 目录：
- {sample}_cell_confident.tsv：VDJ cell barcode的克隆型， 每一条链（TRA和TRB）分别占一行。
- {sample}_cell_confident_count.tsv：VDJ cell barcode的克隆型， 每个细胞占一行。
- {sample}_clonetypes.tsv：VDJ cell barcode每种克隆型的计数和百分比。
- {sample}_match_clonetypes.tsv：VDJ cell barcode与sc-RNA-Seq cell barcode交集的每种克隆型的计数和百分比。当提供了match_dir参数时，才会生产该文件。