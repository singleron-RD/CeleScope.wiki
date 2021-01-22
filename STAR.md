CeleScope调用[STAR](https://github.com/alexdobin/STAR)软件将R2 reads与参考基因组进行比对。

## 输入参数
    
`--outdir` 输出文件路径，必需参数。  

`--sample` 样本名称，必需参数。 

`--assay` 分析方法，必需参数。 

`--fq` cutadapt步骤生成的R2 reads文件路径，必需参数。

`--genomeDir` 基因组目录路径，需要包含fasta, gtf, refFlat文件,必需参数。

`--thread` 运行线程数，默认值为1。

### STAR软件参数:

`--out_unmapped` 输出未比对上基因组的R2 reads。
> --outReadsUnmapped Fastx will output unmapped and partially mapped (i.e. mapped only one
mate of a paired end read) reads into separate Unmapped.out.mate1(2), formatted the same
way as input read (i.e. FASTQ or FASTA).

`--outFilterMatchNmin` 默认值为0。
> alignment will be output only if the number of matched bases is higher than or equal to this value.

`--STAR_param` 默认值为""，其他STAR参数。

## 输出结果

输出结果在03.STAR目录中

`{sample}_Aligned.sortedByCoord.out.bam` bam文件, bam中为Uniquely Mapped Reads。

`{sample}_SJ.out.tab` 
> SJ.out.tab contains high confidence collapsed splice junctions in tab-delimited format.

`{sample}_Log.out`
> Log.out: main log with a lot of detailed information about the run. This is most useful
for troubleshooting and debugging.

`{sample}_Log.progress.out`
> Log.progress.out: reports job progress statistics, such as the number of processed reads, %
of mapped reads etc. It is updated in 1 minute intervals.

`{sample}_Log.Log.final.out`
> Log.final.out: summary mapping statistics after mapping job is complete, very useful for
quality control. The statistics are calculated for each read (single- or paired-end) and then
summed or averaged over all reads. Note that STAR counts a paired-end read as one read,
(unlike the samtools agstat/idxstats, which count each mate separately). Most of the informa-
tion is collected about the UNIQUE mappers (unlike samtools agstat/idxstats which does not
separate unique or multi-mappers). Each splicing is counted in the numbers of splices, which
would correspond to summing the counts in SJ.out.tab. The mismatch/indel error rates are
calculated on a per base basis, i.e. as total number of mismatches/indels in all unique mappers
divided by the total number of mapped bases.

`{sample}_region.log` Picard CollectRnaSeqMetrics结果文件。

`stat.txt` 指标信息，详见报告解读。

## 报告解读

- Uniquely Mapped Reads : reads that mapped uniquely to the genome.

- Multi-Mapped Reads : reads that mapped to multiple locations in the genome.

- Base Pairs Mapped to Exonic Regions : bases in primary alignments that align to a coding base or a UTR base for some gene.

- Base Pairs Mapped to Intronic Regions : bases in primary alignments that align to an intronic base for some gene, and not a coding or UTR base.

- Base Pairs Mapped to Intergenic Regions : bases in primary alignments that do not align to any gene.
