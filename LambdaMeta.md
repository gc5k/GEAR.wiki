**********
![LambdaMeta](https://github.com/gc5k/Pub/blob/master/MetaQC/lambdaMeta.png)

**LambdaMeta for detecting overlapping samples between cohorts**

Working examples are included at the bottom of the page.

****

This function evaluates the quality of summary statistics. It can calculate LambdaMeta for a pair of summary statistics from genetic effects. Under the null hypothesis, LambdaMeta = 1 when the pair of cohorts is completely independent and shows no biological difference, such as different genetic architecture, or technical difference, such as different analysis protocols. When there are overlapping samples, LambdaMeta < 1; when there are biological/technical differences, LambdaMeta > 1.

Demonstration can be downloaded [here](https://www.dropbox.com/s/brj2f0xhrmjo3mi/GWASMeta.zip?dl=0).
***

**Data format for summary statistics**

The meta-data should have the following columns: "SNP", "BETA" (or "OR" for case-control studies), "SE", "A1", "A2", "CHR", "BP", and "P". Although there is no requirement for the order of these columns in a summary statistic file, each file should have these columns. The column names are case-insensitive. "A1" is the reference allele, and "A2" is the other allele. Other columns such as reference allele frequency, standard error of allele frequency can also be included but are not mandatory. 

|SNP  | CHR | BP | A1 | A2 | OR/Beta | SE | P | RAF | RAF_SE|
|-----|-----|----|----|----|---------|----|---|-----|-------|
|snp1 | 1 | 100 | G  | T |1.05 | 0.03 | 0.03 | 0.10 | 0.35 | 0.032|
|snp2 | 2 | 200 |  T  | A |0.95 | 0.033 | 0.12 | 0.3 | 0.03|

The program will automatically eliminate ambiguous loci, such as A/T and G/C loci. In the example above, the second row, which has ambiguous alleles will be eliminated.
Of note, all the summary statistic files should have the same column names, but their order can be different.

**Options**

--key <args>

If the columns names in the summary data differ from defaults, then they should be specified using --key option. For example, in the summary statistic file, This can be done as follows: "--key SNP BETA SE A1 A2 CHR BP P". Pval will be used to calculate genomic inflation factor for each cohort.

--meta-batch <arg>

Specify a file that contains names of all summary data files to be used in a meta-analysis, one file per line:

gwas1.txt

gwas2.txt

...

--qt-size <arg>

Specify a file that lists the sample size corresponding to rows in meta-batch file, e.g.:

100

200

...

--cc-size <arg>

For case-control studies, each line must specify the number of cases and the number of controls for each corresponding cohort, e.g.:

200 300

1000 800

...

--me <arg>

The number of sampled markers for calculating LambdaMeta or --fst. It defaults to 30000 markers.

--verbose

When this option is switched on, detailed results for SNPs that are used for calculating LambdaMete will be saved in "*.lam.gz" for each pair of cohorts. 

Examples

~~~~~~~~~~~~
java -jar gear.jar lam --meta-batch metalist.txt --qt-size qt-sample-size.txt --key SNP BETA SE A1 A2 CHR BP P --out test
java -jar gear.jar lam --meta-batch metalist.txt --qt-size cc-sample-size.txt --key SNP BETA SE A1 A2 CHR BP P --me 50000 --out test
java -jar gear.jar lam --meta-batch metalist.txt --qt-size qt-sample-size.txt --key SNP BETA SE A1 A2 CHR BP P --top 1 --out test
java -jar gear.jar lam --meta-batch metalist.txt --qt-size qt-sample-size.txt --key SNP BETA SE A1 A2 CHR BP P --verbose --out test
~~~~~~~~~~~~

In "*.lmat", please find the lambdameta for each pair of cohorts. 

In "*.gc", please find the lambda_gc for each cohort using the reported pvalues (first column) and the reported beta/se (second column).  These two columns should be nearly identical.  But if they are different, it may indicate come cohorts have uploaded summary results that have already been corrected for lambda_gc.


In "lamB"/"lambF" file, using "ChiExp" and "ChiObs" as x- and y-axis, respectively, a plot can be made for each pair of cohorts. The slop of the line should be very close to 1 if the quality of summary statistics is fairly good.

![Fig3_2](https://github.com/gc5k/Pub/blob/master/MetaQC/Fig3_2.png)
**Heterogeneity inflates LambdaMeta (left), and overlapping samples deflates LambdaMeta (right).**

****

**Working examples**

1. [No overlap samples between cohorts](https://github.com/gc5k/Pub/blob/master/MetaQC/SupData/lam_zeroOverlap.zip) Summary statistics for a pair of cohorts, which has 200 subjects and 10000 loci but no overlapping samples.

2. [100 overlaps samples between cohorts](https://github.com/gc5k/Pub/blob/master/MetaQC/SupData/lam_100Overlap.zip) Summary statistics for a pair of cohorts, which has 300 subjects and 10000 loci and 100 samples are shared between two cohorts. 

****
[Return to GEAR Home](https://github.com/gc5k/GEAR/wiki)