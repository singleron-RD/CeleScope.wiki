mapping_vdj 调用mixcr进行VDJ mapping。


## 输入参数

`--outdir` 输出文件路径，必需参数。  

`--sample` 样本名称，必需参数。 

`--assay` 分析方法，必需参数。 

`--fq` cutadapt步骤生成的R2 reads文件路径，必需参数。

`--not_consensus` 不进行UMI_consensus。

`--species` 'hs' or 'mmu', 默认为'hs'。

`--thread` 线程数，默认值为1。  


## 输出结果
输出结果在03.mapping_vdj目录中。

`{sample}_consensus.fasta` fastqc对R1 reads进行质量评估的结果。

`{sample}_UMI_count_unfiltered.tsv` 每个(barcode, chain, VJ_pair)组合的UMI读数。

`{sample}_UMI_count_filtered1.tsv` 对于每个(barcode, chain）组合，只保留VJ_pair UMI读数最高的记录。

`{sample}_align.txt` 比对结果报告。

`{sample}_alignments.txt` 每条UMI/read 的比对结果。

`stat.txt` 指标信息，详见报告解读。


## 报告解读
If '--not_consensus' argument was used, Reads were used instead of UMIs.

- UMIs(or Reads) Mapped to Any VDJ Gene : UMIs(or Reads) Mapped to any germline VDJ gene segments.

- UMIs(or Reads) with CDR3 : UMIs(or Reads) with CDR3 sequence.

- UMIs(or Reads) with Correct CDR3 : some UMIs(or Reads) with CDR3 might have stop codon and these UMIs(or Reads) are classified as incorrect.

- UMIs(or Reads) Mapped Confidently to VJ Gene : UMIs(or Reads) mapped to VJ gene pairs and with correct CDR3.

- UMIs(or Reads) Mapped to IGH : UMIs(or Reads) mapped confidently to IGH chain.

- UMIs(or Reads) Mapped to IGL : UMIs(or Reads) mapped confidently to IGL chain.

- UMIs(or Reads) Mapped to IGK : UMIs(or Reads) mapped confidently to IGK chain.