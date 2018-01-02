## Mixed model analysis for GWAS data


**Master command**: reml

**Options**

--grm <arg>

Specify the genetic relatedness data.

--grm-list <arg>

Specify the list of genetic relatedness data if more than one grm are involved.

--pheno <arg>

Specify the phenotype file.

--mpheno <arg>

Specify the index of the phenotype. It is defaulted to 1.

--scale <arg>

Standardize the phenotype.

--covar <arg>

Specify the covariate file.

--covar-number <args>

Specify the index/indices for covariates.

--keep <arg>

Specify the samples to be used for analysis.

--minque

If this switch is turned on, minque procedure will be used.

--out

Specify the root of the output files

**Example**
~~~~~~~~~~~
gear reml --grm test --pheno test.phe --mpheno 1 --scale --out test
gear reml --grm test --pheno test.phe --mpheno 1 --minque --out test
gear reml --grm test --pheno test.phe --mpheno 1 --covar test.cov --covar-number 1 2 --out test
~~~~~~~~~~~

Note: "gear" refers to "java -jar gear.jar"; you can specify the memory by "java -jar -Xmx1024M gear.jar".

[Return to GEAR Home](https://github.com/gc5k/GEAR/wiki)