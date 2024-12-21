**EigenGWAS conducts unsupervised F<sub>st</sub> scan for re-sequencing populations**.

**Citation 1:** Chen, G.B., S.H. Lee, ZX Zhu, B Benyamin, MM Robinson, EigenGWAS: finding loci under selection through genome-wide association studies of eigenvectors in structured populations, [**_Heredity_**, 2016, 117:51-61](https://www.nature.com/articles/hdy201625).

**Citation 2:** Qi, GA, et al, EigenGWAS: An online visualizing and interactive application for detecting genomic signatures of natural selection, [**_Mol Ecol Res_**, 2021, 21:1732-44](https://onlinelibrary.wiley.com/doi/abs/10.1111/1755-0998.13370). A new visualized implementation for EigenGWAS is available at [www.EigenGWAS.com](http://www.eigengwas.com/app/EigenGWAS).


The latest EigenGWAS in GEAR can be downloaded [**HERE**](https://github.com/gc5k/GEAR/releases/latest). Demon can be downloaded from [Dropbox](https://www.dropbox.com/sh/7fbp5qn0t1ia0ol/AAALkBZbNsxb_MOXgYUY_qlra?dl=0), or [JianguoCloud](https://www.jianguoyun.com/p/Da5QS7sQ6srwBRjesxE).

**This one is retiring, and a much powerful version has been realized** [here!!](https://github.com/gc5k/gear2).



***


**Master command:** eigengwas

**Options**

--bfile

Specify the genotype files in plink binary format.

--ev

Specify the eigenvectors that are used from EigenGWAS analysis.

--inbred

If the population is inbred, such as Arabidopsis or rice, please switch this option on.

--thread-num 

Specify the number of threads to run the analysis.

**Examples**
~~~~~~
java -jar gear.jar eigengwas --bfile TSI_CEU --ev 2 --out TSI_CEU
java -jar gear.jar eigengwas --bfile Arab --inbred --ev 2 --out arab 
java -jar gear.jar eigengwas --bfile Arab --inbred --ev 2 --thread-num 4 --out arab 
~~~~~~

In addition, EigenGWAS supports data management options ([the full list of data management option for GEAR can be found here](https://github.com/gc5k/GEAR/wiki/Data-management-options)). See examples below.

**Examples of EigenGWAS with data options for SNP selection**
~~~~~~
#chromosome selection
java -jar gear.jar eigengwas --bfile TSI_CEU --ev 2 --chr 1 4-6 --out TSI_CEU
java -jar gear.jar eigengwas --bfile TSI_CEU --ev 2 --not-chr 1 4-6 --out TSI_CEU

#allele frequency selection
java -jar gear.jar eigengwas --bfile TSI_CEU --ev 2 --maf 0.05 --max-maf 0.45 --out TSI_CEU
java -jar gear.jar eigengwas --bfile TSI_CEU --ev 2 --maf-range 0.05-0.3 0.4-0.5 --out TSI_CEU

#SNP extraction and exclusion
java -jar gear.jar eigengwas --bfile TSI_CEU --ev 2 --extract snp_list1.txt --out TSI_CEU
java -jar gear.jar eigengwas --bfile TSI_CEU --ev 2 --exclude snp_list2.txt --out TSI_CEU
~~~~~~

**Examples of EigenGWAS with data option for sample selection**
~~~~~~
#individual selection
java -jar gear.jar eigengwas --bfile TSI_CEU --ev 2 --keep ind_keep.txt --out TSI_CEU
java -jar gear.jar eigengwas --bfile TSI_CEU --ev 2 --remove ind_rem.txt --out TSI_CEU

#family selection
java -jar gear.jar eigengwas --bfile TSI_CEU --ev 2 --keep-fam fam_keep.txt --out TSI_CEU
java -jar gear.jar eigengwas --bfile TSI_CEU --ev 2 --remove-fam fam_rem.txt --out TSI_CEU
~~~~~~

Of course, individuals and SNP selection can be combined together.

**Example with data option for SNP selection**
~~~~~~
java -jar gear.jar eigengwas --bfile TSI_CEU --chr 1 4-6 --keep ind_keep.txt --out TSI_CEU
java -jar gear.jar eigengwas --bfile TSI_CEU --chr 1 4-6 --keep ind_keep.txt --out TSI_CEU
~~~~~~

Of note, eigengwas option combines three steps, as below, in one. If you want to have more flexibility, you can split the whole eigengwas into three steps below.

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
| Chi | Chi-sq test statistic for the marker|
| P | _p_-value |
| P<sub>GC</sub> | _p_-value with GC correction |
| N<sub>1</sub> | Individuals in subgroup 1|
| Freq<sub>1</sub> | Frequency of the reference allele in subgroup 1|
| N<sub>2</sub> | Individuals in subgroup 2|
| Freq<sub>2</sub> | Frequency of the reference allele in subgroup 2|
| F<sub>st</sub> | F<sub>st</sub> between group 1 and group 2|

The EigenGWAS results for HapMap CEU vs TSI cohorts
![CEU_TSI](https://github.com/gc5k/Pub/blob/master/EigenGWAS/GWAS_FST.jpeg)

**The top panel**:  on Chr 2 the peak is _LCT_ (lactase persistence locus), and on Chr 15 is _HERC2_, _p_-value without GC correction.

**The middle panel**: _p_-values with GC correction (P<sub>GC</sub>), in other words with adjustment of genetic drift. 

**The bottom panel**: is the correlation between chi-sq test statistic for each marker and F<sub>st</sub> for each marker.

***********

**EigenGWAS has been applied in such as studies below:**

Recent natural selection causes adaptive evolution of an avian polygenic trait, [**_Science_**, 2017, 358:365-8](http://science.sciencemag.org/content/358/6361/365)

Signatures of negative selection in the genetic architecture of human complex traits, [**_Nat Genet_**, 2018, 50:746-53](https://www.ncbi.nlm.nih.gov/pubmed/29662166)

Heritage genetics for adaptation to marginal soils in barley, [**_Trends in Plant Science_**, 2023, 28, 544-551](https://www.cell.com/trends/plant-science/fulltext/S1360-1385(23)00027-4#secst0031)

Bottom-up perspective – The role of roots and rhizosphere in climate change adaptation and mitigation in agroecosystems, [**_Plant Soil_**](https://link.springer.com/article/10.1007/s11104-024-06626-6)

Deciphering genetic characteristics of South China and North China indigenous pigs through selection signatures, [**_BMC Genomics_**, 2024, 25:1191](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-024-11119-y)

The STROMICS genome study: deep whole-genome sequencing and analysis of 10K Chinese patients with ischemic stroke reveal complex genetic and phenotypic interplay, [**_Cell Discovery_**, 2023, 9:75](https://www.nature.com/articles/s41421-023-00582-8)

PigBiobank: a valuable resource for understanding genetic and biological mechanisms of diverse complex traits in pigs, [**_Nucleic Acids Research_**, 2023, gkad1080](https://academic.oup.com/nar/advance-article/doi/10.1093/nar/gkad1080/7416814)

Genotype-by-environment interactions and local adaptation shape selection in the US National Chip Processing Trial, [**_Theor App Genet_**, 2024, 137:99](https://link.springer.com/article/10.1007/s00122-024-04610-3)

Genomic wide association study and selective sweep analysis identify genes associated with improved yield under drought in Turkish winter wheat germplasm, [**_Sci Reports_**, 2024, 14:8431](https://www.nature.com/articles/s41598-024-57469-1)

Genotype–environment associations reveal genes potentially linked to avian malaria infection in populations of an endemic island bird, [**_Mol Ecology_**, 2024](https://doi.org/10.1111/mec.17329)

Limitations and advantages of using metabolite-based genome-wide association studies: Focus on fruit quality traits, [**_Plant Science_**, 2023, 333:111748](https://www.sciencedirect.com/science/article/abs/pii/S0168945223001656)

Genomic basis of selective breeding from the closest wild relative of large-fruited tomato, [**_Horticulture Research_**, 2023, 10: uhad142](https://academic.oup.com/hr/article/10/8/uhad142/7234335?login=true)

Rapid genetic adaptation to a novel ecosystem despite a large founder event, [**_Mol Ecology_**, 2023, DOI: 10.1111/mec.17121](https://onlinelibrary.wiley.com/doi/full/10.1111/mec.17121)

Landscape genomics reveals adaptive genetic differentiation driven by multiple environmental variables in naked barley on the Qinghai-Tibetan Plateau, [**_Heredity_**, 2023, 131:316–326](https://www.nature.com/articles/s41437-023-00647-0?utm_source=hdy_etoc&utm_medium=email&utm_campaign=toc_41437_131_5-6&utm_content=20231125)

Plant breeding highlights master genes in major regulatory pathways, [**_Mol Plant_**, 2022, 15:391-2](https://www.sciencedirect.com/science/article/abs/pii/S1674205222000612) 

Genetic diversity of North American popcorn germplasm and the effect of population structure on nicosulfuron response, [**_Crop Science_**, 2023](https://acsess.onlinelibrary.wiley.com/doi/epdf/10.1002/csc2.21039)

GGoutlieR: an R package to identify and visualize unusual geo-genetic patterns of biological samples, [**_bioRxiv_**, 2023](https://www.biorxiv.org/content/10.1101/2023.04.06.535838v2.abstract)

Leveraging GWAS for complex traits to detect signatures of natural selection in humans, [**_Cur Opinion in Genet Develop_**, 2018, 53:9-14](https://www.sciencedirect.com/science/article/pii/S0959437X18300121)

A brief history and popularity of methods and tools used to estimate micro-evolutionary
forces, [**_Ecology & Evolution_**, 2021, 11:13723–43](https://onlinelibrary.wiley.com/doi/epdf/10.1002/ece3.8076)

Discovering Loci for Breeding Prospective and Phenology in Wheat Mediterranean Landraces by Environmental and eigenGWAS, [**_Int J Mol Sci_**, 2023, 24:1700](https://www.mdpi.com/1422-0067/24/2/1700)

GWAS Case Studies in Wheat, [**_Genome-wide Association Studies_**, 2022, 341-351](https://link.springer.com/protocol/10.1007/978-1-0716-2237-7_19)

Genome-wide association study of eigenvectors provides genetic insights into selective breeding for tomato metabolites
, [**_BMC Biology_**, 2022, 20:120](https://link.springer.com/article/10.1186/s12915-022-01327-x)

EigenGWAS: An online visualizing and interactive application for detecting genomic signatures of natural selection, [**_Mol Ecol Res_**, 2021, 21:1732-44](https://onlinelibrary.wiley.com/doi/abs/10.1111/1755-0998.13370)

A spectral theory for Wright’s inbreeding coefficients and related quantities, [**_PLoS Genet_**, 2021, 17:e1009665](https://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1009665)

Genetic networks underlying salinity tolerance in wheat uncovered with genome-wide analyses and selective sweeps [**_Theor Appl Genet_**, 2022](https://link.springer.com/article/10.1007/s00122-022-04153-5)

Analysis of historical selection in winter wheat, [**_Theor Appl Genet_**, 2022](https://doi.org/10.1007/s00122-022-04163-3)

Genetic diversity and selection signatures in synthetic-derived wheats and modern spring wheat, [**_Front Plant Sci_**, 2022, 13:877496](https://www.frontiersin.org/articles/10.3389/fpls.2022.877496/full)

Looking for local adaptation: convergent microevolution in Aleppo Pine (_Pinus halepensis_), [**_Genes_**, 2019, 10:673](https://www.mdpi.com/2073-4425/10/9/673)

Genomic associations with bill length and disease reveal drift and selection across island bird populations, [_**Evol Lett**_, 2018, 2:22-36](http://onlinelibrary.wiley.com/doi/10.1002/evl3.38/abstract)

On the importance of time scales when studying adaptive evolution, [_**Evol Lett**_, 2019, 3:240–247](https://onlinelibrary.wiley.com/doi/full/10.1002/evl3.86)

Response to Perrier and Charmantier: On the importance of time scales when studying adaptive evolution, [_**Evol Lett**_, 2019, 3:248–253](https://onlinelibrary.wiley.com/doi/full/10.1002/evl3.112)

LEA 3: Factor models in population genetics and ecological genomics with R, [**_Mol Ecol Res_**, 2021, 21:2738-48](https://onlinelibrary.wiley.com/doi/abs/10.1111/1755-0998.13366)

Trends of genetic changes uncovered by Env- and Eigen-GWAS in wheat and barley, [**_Theor Appl Genet_**, 2022, 135:667–678](https://link.springer.com/article/10.1007/s00122-021-03991-z)

Agronomic, physiological and genetic changes associated with evolution, migration and modern breeding in durum wheat, [_**Front Plant Sci**_, 2021, 12:674470](https://www.frontiersin.org/articles/10.3389/fpls.2021.674470/full)

Inferences of genetic architecture of bill morphology in house sparrow using a high-density SNP array point to a polygenic basis, [**_Mol Ecology_**, 2018, 27:3498-514](https://onlinelibrary.wiley.com/doi/abs/10.1111/mec.14811)

Genomic variation, population history and within-archipelago adaptation between island bird populations, [**_R Soc Open Sci_**, 2021, 8:201146](https://royalsocietypublishing.org/doi/pdf/10.1098/rsos.201146)

A sex-linked supergene controls sperm morphology and swimming speed in a songbird, [**_Nature Ecology & Evolution_**, 2017, 1:1168-76](https://www.nature.com/articles/s41559-017-0235-2)

Social and spatial effects on genetic variation between foraging flocks in a wild bird population, [**_Molecular Ecology_**, 2017, 26:5807-19](http://onlinelibrary.wiley.com/doi/10.1111/mec.14291/full)

Identifying loci with breeding potential across temperate and tropical adaptation via EigenGWAS and EnvGWAS, [**_Molecular Ecology_**, 2019, 28:3544-60](https://onlinelibrary.wiley.com/doi/full/10.1111/mec.15169)

Identification of genes associated with litter size combining genomic approaches in Luzhong mutton sheep, [**_Animal Genetics_**, 2021, 52:545-9](https://onlinelibrary.wiley.com/doi/abs/10.1111/age.13078)

Labelling selective sweeps used in durum wheat breeding from a diverse and structured panel of landraces and cultivars, [**_Biology_**, 2021, 10:258](https://doi.org/10.3390/biology10040258)

Sun et al.’s study led to the underperformance of EigenGWAS, [**_Heredity_**, 2019, 123:283–284](https://www.nature.com/articles/s41437-019-0199-x)

Application of partial least squares in exploring the genome selection signatures between populations, [**_Heredity_**, 2019, 122:288–293](https://www.nature.com/articles/s41437-018-0121-y)

The sockeye salmon genome, transcriptome, and analyses identifying population defining regions of the genome, [**_PLoS ONE_**, 2020, 15:e0240935](https://doi.org/10.1371/journal.pone.0240935)

Whole-genome resequencing provides insights into the evolution and divergence of the native domestic yaks of the Qinghai–Tibet Plateau, [**_BMC Evolutionary Biology_**, 2020, 20:137](https://bmcecolevol.biomedcentral.com/articles/10.1186/s12862-020-01702-8)

Genome-wide analyses reveal footprints of divergent selection and popping-related traits in CIMMYT's maize inbred lines, [**_Journal Experimental Botany_**, 2021, 74:1307-20](https://doi.org/10.1093/jxb/eraa480)

Whole‐genome SNP markers reveal conservation status, signatures of selection, and introgression in Chinese Laiwu pigs, [**_Evolutionary Applications_**, 2021, 14:383-98](https://onlinelibrary.wiley.com/doi/full/10.1111/eva.13124)

Variation among 532 genomes unveils the origin and evolutionary history of a global insect herbivore, [**_Nature Communication_**, 2020, 11:2321](https://www.nature.com/articles/s41467-020-16178-9#author-information)

Identifying the unique characteristics of the Chinese indigenous pig breeds in the Yangtze River Delta region for precise conservation, [**_BMC Genomics_**, 2021, 22:151](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-021-07476-7)

Whole genome variants across 57 pig breeds enable comprehensive identification of genetic signatures that underlie breed features, [**_J Anim Sci Biotech_**, 2020, 11:115](https://jasbsci.biomedcentral.com/articles/10.1186/s40104-020-00520-8)

Characterization of genetic diversity and genome-wide association mapping of three agronomic traits in Qingke barley (_Hordeum Vulgare_ L.) in the Qinghai-Tibet Plateau, [**_Front Genet_**, 2020, 11:638](https://doi.org/10.3389/fgene.2020.00638)

Discovery of selection‐driven genetic differences of Duroc, Landrace, and Yorkshire pig breeds by EigenGWAS and F<sub>st</sub> analyses, [**_Animal Genetics_**, 2020, 51:531-40](https://onlinelibrary.wiley.com/doi/abs/10.1111/age.12946)

Genome-wide variation patterns between landraces and cultivars uncover divergent selection during modern wheat breeding, [**_Theor Appl Genetics_**, 2019, 132:2509–23](https://link.springer.com/article/10.1007/s00122-019-03367-4)

Genome-wide analyses reveal footprints of divergent selection and drought adaptive traits in synthetic-derived wheats, [**_G3_**, 2019, 9:1957-73](https://www.g3journal.org/content/9/6/1957.abstract)

Identifying genetic differences between Dongxiang blue-shelled and white leghorn chickens using sequencing data, [**_G3_**, 2018, 8:469-76](http://www.g3journal.org/content/8/2/469)

Comparison of genetic diversity between Chinese and American soybean (_Glycine max_ (L.)) accessions revealed by high-density SNPs, [**_Front Plant Sci_**, 2017, 8:2014](https://www.frontiersin.org/articles/10.3389/fpls.2017.02014/full)

Genome-wide association study for plant height and grain yield in rice under contrasting moisture regimes, [**_Front Plant Sci_**, 2016, 7:1801](https://www.frontiersin.org/articles/10.3389/fpls.2016.01801/full)

Genomic analysis reveals genes affecting distinct phenotypes among different Chinese and western pig breeds, [**_Sci Reports_**, 2018, 8:13352](https://www.nature.com/articles/s41598-018-31802-x)

Using information of relatives in genomic prediction to apply effective stratified medicine, [**_Sci Reports_**, 2017, 7:42091](https://www.nature.com/articles/srep42091)

Inference on the genetic basis of eye and skin color in an admixed population via Bayesian linear mixed models, [**_Genet_**, 2017, 206:1113-25](http://www.genetics.org/content/206/2/1113)

Ancestors’ dietary patterns and environments could drive positive selection in genes involved in micronutrient metabolism—the case of cofactor transporters, [_**Genes and Nutrition**_, 2017, 12:28](https://genesandnutrition.biomedcentral.com/articles/10.1186/s12263-017-0579-x)

Fast principal components analysis reveals independent evolution of _ADH1B_ gene in Europe and East Asia, [**_Am J Hum Genet_**, 2016, 98:456-72](https://linkinghub.elsevier.com/retrieve/pii/S0002-9297(16)00003-3)

Analysis of selection signatures on the Z chromosome of bidirectional selection broiler lines for the assessment of abdominal fat content, [**_BMC Genomic Data_**, 2021, 22:18](https://bmcgenomdata.biomedcentral.com/articles/10.1186/s12863-021-00971-6)

Consequences of PCA graphs, SNP codings, and PCA variants for elucidating population structure, [**_PLoS ONE_**, 2018, 14: e0218306](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0218306)

Agronomic, physiological and genetic changes associated with evolution, migration and modern breeding in durum wheat, [**_Front Plant Sci_**, 2021:674470](https://www.frontiersin.org/articles/10.3389/fpls.2021.674470/full)

Characterization of the genetic basis of local adaptation of wheat landraces from Iran and Pakistan using genome-wide association study, [**_Plant Genome_**, 2021, e20096](https://acsess.onlinelibrary.wiley.com/doi/10.1002/tpg2.20096)

The pink salmon genome: uncovering the genomic consequences of a strict two-year life-cycle, [**_PLoS ONE_**, 2021, 16:e0255752](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0255752)

**************

[Return to GEAR Home](https://github.com/gc5k/GEAR/wiki)