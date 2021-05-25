**The Haseman-Elston regression for GWAS**

It provides a procedure that estimates the additive variance components for GWAS data.

**Citation**: 

Chen, G.B., Estimating heritability of complex traits from genome-wide association studies using IBS-based Haseman-Elston regression, 2015, [Front Genet:5:107](http://www.frontiersin.org/Statistical_Genetics_and_Methodology/10.3389/fgene.2014.00107/abstract)

Chen, G.B., On the reconciliation of missing heritability for genome-wide association studies, 2016, 
[Euro J Hum Genet, 2016, 24:1810:6](http://www.nature.com/ejhg/journal/v24/n12/abs/ejhg201689a.html)

* * *
**Master command: he**

There are three kinds of Haseman-Elston regressions implemented. The three options are

1. --sd: it models the phenotype as (y-y)<sup>2</sup>

2. --ss: it models the phenotype as (y+y)<sup>2</sup>

3. --cp: it models the phenotype as y*y

--grm

This option will read a pair of files: file.grm.gz, file.grm.id. The grm files can be generated with [**grm**](https://github.com/gc5k/GEAR/wiki/Whole-genome-wide-relatedness) option.

--grm-list

This option provides a file which contains a list of grm file pairs. For example, if the file reads as:

file1

file2

...

fileN

then GEAR will search for pairs fileX.grm.gz and fileX.grm.id.

--grm-bin

This option provides a pair of files: file.grm.bin (binary format), file.grm.id.  The grm binary files can be generated with [GCTA](http://www.complextraitgenomics.com/software/gcta/index.html).

--grm-bin-list

Analogous to grm-list, but in this case GEAR searches for fileX.grm.bin and fileX.grm.id.

--grm-cutoff

This option specifies the cut-off for grm.  Any grm scores greater than the cutoff will be discarded.

**Notes:** neither grm-cutoff nor grm-abs-cutoff works for grm-list and grm-bin-list options.

--pheno

This option specifies the phenotype file, in which the first column is family IDs, the second column is individual IDs, and the rest are phenotype columns.  Missing values were "-9", "NA", "na", "-Inf", and "Inf". 
 
--mpheno

This option specifies the target trait or phenotype column that is used in Haseman-Elston regression. By default, mpheno=1, meaning the first phenotype column (i.e. the third column in the phenotype file).

--scale

This option will standardize the phenotype.

--keep

If specifies the individuals should be kept in the analysis.

--jackknife/--jk

Jackknife for evaluating the sampling variance for HE regression.

**Examples**

~~~~~
gear he --sd --grm test --pheno test.phe --out he-test --scale
gear he --sd --grm test --pheno test.phe --jk --out he-test --scale

gear he --sd --grm test --pheno test.phe --grm-cutoff 0.1 --out he-test
gear he --sd --grm test --scale --pheno test.phe --mpheno 1 --out he-test

gear he --cp --grm test --pheno test.phe --mpheno 1  --covar test.cov --covar-number 1 3 --keep keep.txt --out he-test
gear he -ss --grm-list mgrm.txt --pheno test.phe --covar test.cov --covar-number 1 2 3 --keep keep.txt --out mgrm
~~~~~

This work has been cited by

***

Measuring missing heritability: Inferring the contribution of common variants, [PNAS, 2014, 111:e5272-e5281](https://doi.org/10.1073/pnas.1419064111)

Implications of simplified linkage equilibrium SNP simulation, [PNAS, 2015, 112:e5449-e5451](https://doi.org/10.1073/pnas.1502868112)

Reply to Lee: Downward bias in heritability estimation is not due to simplified linkage equilibrium SNP simulation, [PNAS, 2015, 112:e5452-e5453](https://doi.org/10.1073/pnas.1511370112)

Relationship between LD Score and Haseman-Elston Regression, [bioRxiv, 2015](https://doi.org/10.1101/018283)

Mixed Model with Correction for Case-Control Ascertainment Increases Association Power, [Am J Hum Genet, 2015, 96:720-730](https://doi.org/10.1016/j.ajhg.2015.03.004)


DNA methylation in Arabidopsis has a genetic basis and shows evidence of local adaptation, [eLife, 2015, e05255](https://doi.org/10.7554/elife.05255)


Mixed Model with Correction for Case-Control Ascertainment Increases Association Power, [Am J Hum Genet, 2015, 96:720-730](https://doi.org/10.1016/j.ajhg.2015.03.004)

Disease and Polygenic Architecture: Avoid Trio Design and Appropriately Account for Unscreened Control Subjects for Common Disease, [Am J Hum Genet, 2016, 98:382-391](https://doi.org/10.1016/j.ajhg.2015.12.017)

An efficient method to handle the ‘large p, small n’ problem for genomewide association studies using Haseman–Elston regression, [J Genetics, 2016, 95:847-852](https://doi.org/10.1007/s12041-016-0705-3)

EigenGWAS: finding loci under selection through genome-wide association studies of eigenvectors in structured populations, [Heredity, 2016, 117:51-61](https://doi.org/10.1038/hdy.2016.25)

On the reconciliation of missing heritability for genome-wide association studies, [Euro J Hum Genet, 2016, 24:1810-1816](https://doi.org/10.1038/ejhg.2016.89)

Genome-wide association analyses using electronic health records identify new loci influencing blood pressure variation, [Nat Genet, 2016, 49:54-64](https://doi.org/10.1038/ng.3715)

Reproduction and In-Depth Evaluation of Genome-Wide Association Studies and Genome-Wide Meta-analyses Using Summary Statistics, [G3, 2017, 7:943-952](https://doi.org/10.1534/g3.116.038877)

Partitioning Phenotypic Variance Due to Parent-of-Origin Effects Using Genomic Relatedness Matrices, [Behavior Genetics, 2017, 48:67-79](https://doi.org/10.1007/s10519-017-9880-0)

A unified framework for variance component estimation with summary statistics in genome-wide association studies, [Annals of Appl Stat, 2017, 11:2027-2051](https://doi.org/10.1214/17-aoas1052)

Statistical properties of simple random-effects models for genetic heritability, [Electronic Journal of Statistics, 2018, 12:321-358](https://doi.org/10.1214/17-ejs1386)

Quantitative analysis of population-scale family trees with millions of relatives, [Science, 2018, 360:eaam9309](https://doi.org/10.1126/science.aam9309)

A large electronic-health-record-based genome-wide study of serum lipids, [Nature Genetics, 2018, 50:401-413](https://doi.org/10.1038/s41588-018-0064-5)

A new genomic prediction method with additive-dominance effects in the least-squares framework, [Heredity, 2018,  121:196-204](https://doi.org/10.1038/s41437-018-0099-5)

A scalable estimator of SNP heritability for biobank-scale data, [Bioinformatics, 2018, 34:i187-i194](https://doi.org/10.1093/bioinformatics/bty253)

Estimating SNP-Based Heritability and Genetic Correlation in Case-Control Studies Directly and with Summary Statistics, [Am J Hum Genet, 2018, 103:89-99](https://doi.org/10.1016/j.ajhg.2018.06.002)

A Large Multiethnic Genome-Wide Association Study of Adult Body Mass Index Identifies Novel Loci, [Genetics, 2018, 210:499-515](https://doi.org/10.1534/genetics.118.301479)

The Relationship Between Population Attributable Fraction and Heritability in Genetic Studies, [Front Genet, 2018, 9:352](https://doi.org/10.3389/fgene.2018.00352)

Genome-wide interaction study of a proxy for stress-sensitivity and its prediction of major depressive disorder, [PLOS ONE, 2018, 13:e0209160](https://doi.org/10.1371/journal.pone.0209160)

Genome-Wide Association Studies and Heritability Estimation in the Functional Genomics Era, In: Om P. Rajora (Eds.), [Population Genomics, 2018, 361-425](https://doi.org/10.1007/13836_2018_12)

Efficient estimation and applications of cross-validated genetic predictions, [bioRxiv, 2019](https://doi.org/10.1101/517821)

Fast estimation of genetic correlation for Biobank-scale data, [bioRxiv, 2019](https://doi.org/10.1101/525055)

Correlations between relatives: From Mendelian theory to complete genome sequence, [Genetic Epidemiology, 2019, 43:577-591](https://doi.org/10.1002/gepi.22206)

Estimating variance components in population scale family trees, [PLOS Genetics, 15:e1008124](https://doi.org/10.1371/journal.pgen.1008124)

Genetic correlations of psychiatric traits with body composition and glycemic traits are sex- and age-dependent, [Nat Comm, 2019, 10:5765](https://doi.org/10.1038/s41467-019-13544-0)

A Robust Method Uncovers Significant Context-Specific Heritability in Diverse Complex Traits, [Am J Hum Genet, 2020, 106:71-91](https://doi.org/10.1016/j.ajhg.2019.11.015)

A rapid genomic selection method combining Haseman-Elston (HE) model and algorithm for proven and young (APY), [Mol Breed, 2020, 40:12](https://doi.org/10.1007/s11032-019-1095-z)

Efficient Estimation and Applications of Cross-Validated Genetic Predictions to Polygenic Risk Scores and Linear Mixed Models, [J Comput Biol, 2020, 27:599-612](https://doi.org/10.1089/cmb.2019.0325)

Heritability jointly Explained by Host Genotype and Microbiome:Will Improve Traits Prediction?, [bioRxiv, 2020](https://doi.org/10.1101/2020.04.25.061226)

On Negative Heritability and Negative Estimates of Heritability, [Genetics, 2020, 215, genetics.303161.2020](https://doi.org/10.1534/genetics.120.303161)

Statistical methods for SNP heritability estimation and partition: A review, [Comput Struct Biotech J, 2020, 18:1557-1568](https://doi.org/10.1016/j.csbj.2020.06.011)

Dissecting the heritable risk of breast cancer: from statistical methods to susceptibility genes, [Seminars in Cancer Biology, 2020, 72:175-184](https://doi.org/10.1016/j.semcancer.2020.06.001)

Estimating SNP heritability in presence of population substructure in biobank-scale datasets, [bioRxiv, 2020](https://doi.org/10.1101/2020.08.05.236901)

Heritability jointly explained by host genotype and microbiome: will improve traits prediction?, [Briefings in Bioinformatics, 2020, bbaa175](https://doi.org/10.1093/bib/bbaa175)

Exploring the Link Between Additive Heritability and Prediction Accuracy From a Ridge Regression Perspective, [Frontiers in Genetics, 2021, 11:581594](https://doi.org/10.3389/fgene.2020.581594)

Estimation of non-additive genetic variance in human complex traits from a large sample of unrelated individuals, [Am J Hum Genet, 2021, 108:786-798](https://doi.org/10.1016/j.ajhg.2021.02.014)

Subsampling Technique to Estimate Variance Component for UK-Biobank Traits, [Frontiers in Genetics, 2021, 12:612045](https://doi.org/10.3389/fgene.2021.612045)

Efficient Genomic Control for Mixed Model Associations in Large-scale Population, [bioRxiv, 2021](https://doi.org/10.1101/2021.03.10.434745)


[Return to GEAR Home](https://github.com/gc5k/GEAR/wiki)