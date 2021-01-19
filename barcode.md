# Barcode

R1 reads包含cell barcode和UMI， R2 reads包含基因信息。celescope中R1 reads的结构用字母+数字表示，例如C8L16C8L16C8L1U12T18，其中   
    `C` cell barcode  
    `L` linker  
    `U` UMI  
    `T` poly T  
    字母后面的数字代表碱基数目。

Barcode这一步骤从R1 reads中拆分出cell barcode和UMI，同时对错误的R1 reads进行过滤。  

错误的R1 reads包括：
- reads without linker  
linker序列错误。linker与linker白名单中所有linker的mismatch大于2。
- reads without correct barcode  
barcode序列错误：barcode与barcode白名单中所有barcode的mismatch大于1。
- reads without polyT  
定义的polyT区域的T的碱基数量少于10个。
- low quality reads  
barcode和UMI区域测序质量低的reads，参见`--lowQual`和`--lowNum`。


## 输入参数

`--outdir` 输出文件路径，必需参数。  

`--sample` 样本名称，必需参数。 

`--assay` 分析方法，必需参数。 

`--fq1` read1 fastq文件，必需参数。   

`--fq2` read2 fastq文件，必需参数。 

`chemistry` 如果是Singleron GEXSCOPE文库，使用默认值auto，自动检测R1 reads使用的chemistry。  
如果是其他文库类型，则将chemistry设置为customized，同时需要填写pattern，whitelst，linker三个参数。 

`--pattern` R1 reads的结构，例如C8L16C8L16C8L1U12T18。  

`--whitelist` cell barcode白名单文件路径，每行一个cell barcode。

`--linker` linker白名单文件路径，每行一个linker。

`--lowQual` 在cell barcode和UMI中的碱基的phred值低于lowQual的将被认为是低质量碱基，默认值为0。  

`--lowNum` 被允许的lowQual的最大值，默认值为2。  

`--nopolyT` 输出without polyT的R1 reads。  
    
`--noLinker` 输出without linker的R1 reads。  

`--allowNoPolyT` 不对polyT进行过滤。 

`--allowNoLinker` 不对linker进行过滤。 

`--thread` 线程数，默认值为1。  


## 输出结果
输出结果在01.barcode目录中

`fastqc.zip和fastqc.html` fastqc对R1 reads进行质量评估的结果。

`{sample}_2.fq.gz` 拆分后的R2 reads。barcode和UMI包含在read name中，read name的格式为 `{barcode}_{UMI}_None_{read ID}`，None为保留字段。

`stat.txt` 指标信息，详见报告解读。


## 报告解读
-  Raw Reads: total reads from FASTQ files.

-  Valid Reads: reads pass filtering(filtered: reads without poly T, reads without linker, reads without correct barcode or low quality reads).

-  Q30 of Barcodes: percent of barcode base pairs with quality scores over Q30.

-  Q30 of UMIs: percent of UMI base pairs with quality scores over Q30.