- 提供已知细胞类型的marker，对每个cluster进行细胞类型注释  
示例：  
```
multi_rna\
 --mapfile ./test.mapfile\
 --chemistry scopeV2.1.1\
 --genomeDir /SGRNJ/Public/Database/genome/homo_mus\
 --type_marker_tsv ./test_marker.tsv
```
type_marker_tsv文件有表头的tsv文件，第一列cell_type，第二列marker  
示例：
```
cell_type	marker
Alveolar	"CLDN18,FOLR1,AQP4,PEBP4"
Endothelial	"CLDN5,FLT1,CDH5,RAMP2"
Epithelial	"CAPS,TMEM190,PIFO,SNTN"
Fibroblast	"COL1A1,DCN,COL1A2,C1R"
B_cell	"CD79A,IGKC,IGLC3,IGHG3"
Myeloid	"LYZ,MARCO,FCGR3A"
T_cell	"CD3D,TRBC1,TRBC2,TRAC"
Mast_cell	"KIT,GATA2"
Langerhans_cells	"CD207,FCER1A"
LUAD	"NKX2-1,NAPSA,EPCAM"
LUSC	"TP63,KRT5,KRT6A,KRT6B,EPCAM"
```
结果文件为{sample}/06.analsis/{sample}_auto_assign/{sample}_auto_cluster_type.tsv；  
如果cell_type是“NA”表明给定的marker不足以鉴定该cluster

- 如果已经运行完celescope流程，则可以只运行analysis这一步骤进行注释  
示例：  
```
celescope rna analysis \
 --matrix_file .//test1/05.count/test1_matrix.tsv.gz \
 --sample test1 \
 --outdir .//test1/06.analysis \
 --assay rna  \
 --type_marker_tsv ./test_marker.tsv
```