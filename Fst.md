**F<sub>st</sub> statistic is commonly used for quantifying population structure with a prior for grouping.**

---------------------------------

The early credit of constructing F<sub>st</sub> should go to 
> 1. Sewall Wright, **The genetical structure of populations**, _Annals of Eugentics_, 1951, 15:323-54
> 2. Clark Cockerham, **The analyses of gene frequencies**, _Genetics_, 1973, 74:679-700

and it was matured and widely accepted since the work below 
> 3. Bruce Weir & Clark Cockerham, **Estimating F-statistics for the analysis of population structure**, _Evolution_, 1984, 1358-70

A recent comprehensive discussion of F<sub>st</sub> can be found by
 
> 4. Gaurav Bhatia, Nick Patterson, Sriram Sankararaman, et al., **Estimating and interpreting F<sub>st</sub>: the impact of rare variants**, _Genome Research_, 2013, 23:1514-21


***

**Master command:** fst

**options**

--bfile 

> Specify the binary genotype data.

--group

> Specify the grouping of the population. A typical group file has three mandatory columns: family id, individual id, and group, respectively. It may read as below (no title line)

|family ID| individual ID | group|
|--------|-------|-------|
|CEU | Ind1 | 1|
|CEU|Ind2 | 1|
|CHB | Ind1 | 1|
|CHB |Ind2 | 1|

**Examples**

~~~~
java -jar gear.jar fst --bfile test --group test.txt --out test
~~~~
