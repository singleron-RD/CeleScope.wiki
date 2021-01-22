CeleScope调用cutadapt软件去除R2 reads中的接头序列。默认的接头序列包括：
- polyT=A{18}，即18个A碱基。如果Read 2中测到了poly A（T)序列，说明插入片段过短，导致测穿。
- p5=AGATCGGAAGAGCACACGTCTGAACTCCAGTCA， illumina p5 adapter。

## 输入参数
    
`--outdir` 输出文件路径，必需参数。  

`--sample` 样本名称，必需参数。 

`--assay` 分析方法，必需参数。 

`--fq` Barcode步骤生成的R2 reads文件路径，必需参数。

`--thread` 运行线程数，默认为2。

`--umi_consensus` 加入这一参数时，会将相同UMI的reads合并为一条reads。合并方式参见 `celescope.tools.Fastq.dumb_consensus`。

### cutadapt软件参数：

`--insert` 默认值为150。
> To shorten each read down to a certain length, use the --length option or the short version -l.

`--adapt` 默认值为polyT=A{18}，p5=AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC。
> adapter sequence.

`--minimum_length` 默认值为20。
> Discard processed reads that are shorter than LENGTH.

`--nextseq-trim` 默认值为20。
> Some Illumina instruments use a two-color chemistry to encode the four bases. This includes the NextSeq and the NovaSeq. In those instruments, a ‘dark cycle’ (with no detected color) encodes a G. However, dark cycles also occur when sequencing “falls off” the end of the fragment. The read then contains a run of high-quality, but incorrect “G” calls at its 3’ end.

> Since the regular quality-trimming algorithm cannot deal with this situation, you need to use the --nextseq-trim option: `cutadapt --nextseq-trim=20 -o out.fastq input.fastq`
This works like regular quality trimming (where one would use -q 20 instead), except that the qualities of G bases are ignored.

`--overlap` 默认值为10。
> Since Cutadapt allows partial matches between the read and the adapter sequence, short matches can occur by chance, leading to erroneously trimmed bases. For example, roughly 25% of all reads end with a base that is identical to the first base of the adapter. To reduce the number of falsely trimmed bases, the alignment algorithm requires that, by default, at least three bases match between adapter and read. This minimum overlap length can be changed globally (for all adapters) with the parameter --overlap (or its short version -O).


## 输出结果

输出结果在02.cutadapt中，共有3个输出文件

`cutadapt.log` cutadapt运行log。

`{sample}_clean_2.fq.gz` R2 reads clean data。

`stat.txt` 指标信息，详见报告解读。

## 报告解读

- Reads with Adapters : reads with sequencing adapters or reads two with poly A(read-through adpaters).

- Reads too Short : reads with read length less than 20bp after trimming.

- Reads Written : reads pass filtering.

- Base Pairs Processed : total processed base pairs.

- Base Pairs Quality-Trimmed : bases pairs removed from the end of the read whose quality is smaller than the given threshold.

- Base Pairs Written : base pairs pass filtering.
