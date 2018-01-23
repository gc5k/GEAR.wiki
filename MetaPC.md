***********

**Meta-PCA for the inference of population structure**

![MetaPC](https://github.com/gc5k/Pub/blob/master/MetaQC/Fig2.png)


This function uses reported allele frequencies to infer the genetic origin of cohorts.

**Citation:** [_Euro J Hum Genet_, 2017, 25:137-146](http://www.nature.com/ejhg/journal/v25/n1/abs/ejhg2016106a.html)


************

**Data format for summary statistics**

A summary statistic file should have these columns: "SNP", "CHR", "A1", "A2", "CHR", and "RAF". Although the keywords are case-insensitive, and there is no requirement for the order of these columns. "A1" is the reference allele, and "A2" is the other allele. Other columns such as reference allele frequency, standard error of allele frequency can also be included. 

|SNP  | CHR | A1 | A2 | RAF |
|-----|-----|----|----|-----|
|snp1 | 1 |  G  | T | 0.35 |
|snp2 | 2 |  T  | A | 0.03 |

NOTE: when using --key option the keywords are case-insensitive and should exactly match the field names in your data.

Ambiguous loci, such as A/T and G/C loci, will be eliminated automatically. In this example, the second row, which has ambiguous alleles, A/T, will be eliminated.

********************

**Master command:** mpc

**Options**

--meta-batch <arg>

Specify a file that lists names of all summary data files to be used in a meta-analysis, one file per line:

gwas1.txt

gwas2.txt

...

--qt-size <arg>

Specify the file in which each line contains the sample size corresponding to rows in meta-batch.

100

200

...

--cc-size <arg>

Specify the file in which each line contains the numbers of cases and controls corresponding to each cohort in meta-batch, e.g.

200 300

1000 800

...

--key <args>

Although summary statistic files have the columns required, their names may be different. For the field names specified as the example above, the option is "--key SNP CHR A1 A2 RAF". The first five parameters passed into --key should be in the order for SNP, CHR, A1, A2, and RAF.

--chr

Specify the chromosome for analysis. Otherwise will use all autosome.

--beta

When this option is switched on, "RAF" that specified in --key will be treated as genetic effect. 

--keep-atgc

When this option is switched on, the palindromic loci are also used for analysis. 

Examples

~~~~~~~~~~~~
java -jar gear.jar mpc --meta-batch metalist.txt --qt-size qt-sample-size.txt --key SNP CHR A1 A2 RAF --out test
~~~~~~~~~~~~

The results will be written into:
'*.msnp' is for SNPs chosen to generate meta-pca.
'*.crm' is for correlation matrix for generating eigenvalues and eigenvector.
'*.mval' is for eigenvalues.
'*.mvec' is for eigenvector.

[Return to GEAR Home](https://github.com/gc5k/GEAR/wiki)