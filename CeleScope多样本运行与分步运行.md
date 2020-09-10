CeleScope包含多样本运行脚本，接口为multi_{assay}  

以Single Cell RNA-Seq为例：  
- 激活conda环境
```
conda activate celescope
```

- 编写并运行如下脚本，会生成 ./shell/{sample}.sh 文件  
示例：
```
multi_rna\
 --mapfile ./20200729_2.mapfile\
 --chemistry scopeV2.1.1\
 --genomeDir /SGRNJ/Public/Database/genome/homo_mus\
 --thread 4\
 --mod shell
```

#### 编写test.mapfile  
test.mapfile包含三列, 每列之间用tab分割；每一行是一个样本   
第一列：fastq前缀  
第二列：fastq所在文件夹  
第三列：{sample}（即生成文件的前缀）  

mapfile示例：
```
$cat ./20200729_2.mapfile
R2007197	/SGRNJ/DATA_PROJ/2003/20200728	S20071508_D_TS
R2007198	/SGRNJ/DATA_PROJ/2003/20200728	S20071509_D_TS

$ls -l /SGRNJ/DATA_PROJ/2003/20200728
-rw-r--r--. 1 download ssh.bioinfo 1.2G Jul 29 00:50 R2007198_L2_2.fq.gz
-rw-r--r--. 1 download ssh.bioinfo 1.3G Jul 29 00:21 R2007198_L2_1.fq.gz
-rw-r--r--. 1 download ssh.bioinfo 1.3G Jul 28 23:52 R2007197_L2_2.fq.gz
-rw-r--r--. 1 download ssh.bioinfo 1.4G Jul 28 23:23 R2007197_L2_1.fq.gz

```

- 在根目录下运行./shell/{sample}.sh 文件  
示例：
```
sh ./shell/S20071508_D_TS.sh
```
可以只运行其中的某些步骤，例如只运行STAR比对这一步：   
```
celescope rna STAR --fq .//S20071508_D_TS/02.cutadapt/S20071508_D_TS_clean_2.fq.gz --sample S20071508_D_TS --genomeDir /SGRNJ/Public/Database/genome/homo_sapiens/ensembl_92 --thread 6 --outdir .//S20071508_D_TS/03.STAR --assay rna
```
```

- 在根目录下运行./shell/{sample}.sh 文件  
示例：
```
sh ./shell/S20071508_D_TS.sh
```
可以只运行其中的某些步骤，例如只运行STAR比对这一步：   
```
celescope rna STAR --fq .//S20071508_D_TS/02.cutadapt/S20071508_D_TS_clean_2.fq.gz --sample S20071508_D_TS --genomeDir /SGRNJ/Public/Database/genome/homo_sapiens/ensembl_92 --thread 6 --outdir .//S20071508_D_TS/03.STAR --assay rna
```