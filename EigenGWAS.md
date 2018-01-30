**EigenGWAS is designed to find ancestry informative markers (AIM) and loci under selection. The phenotype of eigenGWAS is an eigenvector generated from gwas data.**

**Citation:** Chen, G.B., S.H. Lee, ZX Zhu, B Benyamin, MM Robinson, EigenGWAS: finding loci under selection through genome-wide association studies of eigenvectors in structured populations, [_Heredity_, 2016, 117:51-61](http://www.nature.com/hdy/journal/v117/n1/abs/hdy201625a.html)


Demon can be downloaded from [HERE@dropbox](https://www.dropbox.com/sh/7fbp5qn0t1ia0ol/AAALkBZbNsxb_MOXgYUY_qlra?dl=0), if not available in China, please try [THERE@JianguoCloud](https://www.jianguoyun.com/p/Da5QS7sQ6srwBRjesxE).
***

**Master command:** eigengwas

**Options**

--bfile

Specify the genotype files in plink binary format.

--ev

Specify the eigenvectors that are used from EigenGWAS analysis.

--keep

Specify the samples for analysis.

--inbred

If the population is inbred, such as Arabidopsis or rice, please put this option into command.

**Examples**
~~~~~~
java -jar gear.jar eigengwas --bfile TSI_CEU --ev 1 --out TSI_CEU
~~~~~~

Of note, eigengwas combines three steps, as below, in one. If you want to have more flexibility, you can split the whole eigengwas into three steps below.

~~~~~~
java -jar gear.jar grm --bfile TSI_CEU --out TSI_CEU 
java -jar gear.jar pca --grm TSI_CEU --ev 10 --out TSI_CEU
java -jar gear.jar egwas --bfile TSI_CEU --pheno TSI_CEU.eigenvec --mpheno 1 --out TSI_CEU
~~~~~~
The first step generates genetic relationship matrix for samples (TSI_CEU.grm.gz, TSI_CEU.grm.id); the second step generates the top 10 eigenvalues and eigenvectors (TSI_CEU.eigenval and TSI_CEU.eigenvec); the third step runs linear model for selected eigenvector, which is generated in the second step.


In the output file TSI_CEU.egwas, it contains fields

| Field | Content | 
|---------|---|
| SNP     | SNP ID |
| CHR     | Chromosome ID|
| BP | Position |
|RefAllele | Reference allele|
| AltAllele | Alternative allele|
| Freq | Frequency of the reference allele|
| Beta | eigenGWAS effect |
| SE | Standard deviation |
| P | _p_-value |
| P<sub>GC</sub> | _p_-value with GC correction |
| Chi | Chi-sq test statistic for the marker|
| N<sub>1</sub> | Individuals in subgroup 1|
| Freq<sub>1</sub> | Frequency of the reference allele in subgroup 1|
| N<sub>2</sub> | Individuals in subgroup 2|
| Freq<sub>2</sub> | Frequency of the reference allele in subgroup 2|
| F<sub>st</sub> | F<sub>st</sub> between group 1 and group 2|

Plot the result for HapMap CEU vs TSI cohorts
![CEU_TSI](https://github.com/gc5k/Pub/blob/master/EigenGWAS/GWAS_FST.jpeg)

At the top panel,  on Chr 2 the peak is _LCT_ (lactase persistence locus), and on Chr 15 is _HERC2_, _p_-value without GC correction.

At the middle panel, _p_-values with GC correction (P<sub>GC</sub>), in other words with adjustment of genetic drift. 

At the bottom panel, is the correlation between chi-sq test statistic for each marker and F<sub>st</sub> for each marker.

***********

**EigenGWAS has been applied in such as studies below:**

Genomic associations with bill length and disease reveal drift and selection across island bird populations, [_**Evolution Letters**_, 2018](http://onlinelibrary.wiley.com/doi/10.1002/evl3.38/abstract)

Recent natural selection causes adaptive evolution of an avian polygenic trait, [**_Science_**, 2017, 358:368-9](http://science.sciencemag.org/content/358/6361/365)

A sex-linked supergene controls sperm morphology and swimming speed in a songbird, [**_Nature Ecology & Evolution_**, 2017, 1:1168-76](https://www.nature.com/articles/s41559-017-0235-2)

Social and spatial effects on genetic variation between foraging flocks in a wild bird population, [**_Molecular Ecology_**, 2017, 26:5807-19](http://onlinelibrary.wiley.com/doi/10.1111/mec.14291/full)

Ancestors’ dietary patterns and environments could drive positive selection in genes involved in micronutrient metabolism—the case of cofactor transporters, [_**Genes and Nutrition**_, 2017, 12:28](https://genesandnutrition.biomedcentral.com/articles/10.1186/s12263-017-0579-x)

***********
The latest GEAR package can be found [here](https://github.com/gc5k/GEAR/releases/latest).

[Return to GEAR Home](https://github.com/gc5k/GEAR/wiki)