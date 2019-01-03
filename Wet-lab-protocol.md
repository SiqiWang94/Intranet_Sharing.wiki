Ribo-seq protocol
==========

超速离心提取polysome
---------
1.	收集样本。将植物组织迅速放入液氮中，在事先预冷的研磨皿中磨碎，装入50ml管中。 
2.	配制溶液 ①PEB（Polysome Extraction Buffer） ②Cushion ③RNID 
3.	倒取H0、H2、H12的植物样本10ml，各加配制好的PEB溶液15ml，室温旋转混匀10mins，4000 g 离心5mins。取出时放冰上。 
4.	吸取悬浊液，配平，12000 g 离心15mins。 
5.	取新离心管，向管底加入Cushion 8 ml，小心将澄清的离心液加入溶液上方，避免混合。 
6.	用PEB溶液将离心管配平（<0.05g），4℃50000 g 离心4小时。 
7.	将离心管小心取出，置于冰上，弃去液体，水洗瓶身3遍，加入150μl RNID，转移至EP管中，测OD值。 
8.	RNase I室温酶切1小时。

TRIzol法提RNA
-------
9.	加入1ml TRIzol试剂，室温孵育5mins。
10.	每1ml TRIzol 加入0.2ml氯仿，震荡混匀15s，室温孵育2-3mins。 
11.	4℃ 12000 g 离心15mins。 
12.	将水相的RNA转移至一干净离心管中。 
13.	加入0.5ml异丙醇/1ml TRIzol，混匀，孵育10mins。 
14.	4℃ 12000 g 离心10mins，用枪头弃去上清。 
15.	1ml 75%乙醇洗沉淀，轻轻震荡使沉淀重悬。 
16.	4℃ 7500 g 离心5mins，用枪头弃去上清。 
17.	开盖空气中晾干RNA沉淀。 
18.	20μl超纯水溶解RNA样品。

跑胶回收 
--------
19.	配置17%尿素变性聚丙烯酰胺凝胶 

| Reagent| Final| Volume for 20mL  |
|:---:|:---:|:---:|
| Urea| 7M| 8.4g |
| 10× TBE|1×|2mL|
| 40% Acryl/Bis| 17%|8.5mL|
| H2O|-|add to 20mL|
|TEMED|-|10μL|
|10% APS|-|200μL|

20.	电泳跑胶 
21.	切下目的片段，加入RNA 胶回收液(按下表配制)进行回收过夜。 

| Reagent| Stock| Final |Volume for 5mL  |
|:---:|:---:|:---:|:---:|
|Tris 8.0| 1M|10mM|50μL|
|NaAc pH5.2|3M|300mM|500μL|
|EDTA|0.5M|1mM|10μL |

22.	柱子过滤，4℃ ,12000 g离心1min. 
23.	加入60μLNaAc,700μL 异丙醇，1μL糖原，-20℃静置沉淀1小时。 
24.	4℃ 12000 g 离心30mins。 
25.	弃去上清，加入1mL 75%乙醇洗沉淀，4℃ 12000 g 离心10mins。 
26.	弃去上清，空气中干燥，加20μL超纯水溶解。

建库 
---------
27.	按下表加入试剂，37℃金属浴60mins，去3’磷酸化。

| Reagent|Volume for 30（μL）|
|:---:|:---:|
|RNA|-|
|10×T4 PNK buffer|3 |
|RNA inhibitor|1|
|T4 polynucleotide kinase|1.5 |
| H2O|add to 30|

28.	按下表加入试剂，-20℃静置60mins，沉淀回收RNA。 

| Reagent|Volume（μL）|
|:---:|:---:|
|Reaction buffer|30|
|Glycogen|1|
|3M NaAc|10|
|H2O|59|
|ISO|120|

29.	4℃16000 g离心30mins。 
30.	弃去上清，加入500μL 75%乙醇，4℃16000 g离心10mins. 
31.	去乙醇，空气中晾干，加入11.25μL超纯水溶解RNA沉淀。 
32.	将去磷酸化的产物75℃变性2mins后，立即放置冰上2mins。 
33.	按下表加入试剂，37℃金属浴10mins。 

| Reagent|Volume（μL）|
|:---:|:---:|
|RNA|11.25|
|10×PolyA buffer|2.5 |
|10mM ATP|2.5|
|RII|1|
| H2O|7.25|
| PolyAase|0.5|

34.	按下表加入试剂，-20℃静置60mins，沉淀回收RNA。 

| Reagent|Volume（μL）|
|:---:|:---:|
|RNA|25|
|Glycogen|1|
|3M NaAc|10|
|H2O|75|
|ISO|120|

35.	4℃16000 g离心30mins。 
36.	弃去上清，加入1000μL 75%乙醇，4℃16000 g离心10mins. 
37.	去乙醇，空气中晾干，加入10μL超纯水溶解RNA沉淀。

ExRNA-seq protocol
==================
血浆样本的获取
-------------
1. 	血液样品应在收集后2小时内处理完毕，处理过程注意避免RNA酶污染。
2.	采用21gauge采血针，通过外周静脉穿刺收集10ml全血放置于 K2EDTA抗凝静脉真空采血管，轻轻颠倒8-10次。
3.	在4℃下1,900 x g离心10min。
4.	将上层清液转移到新管中，避免触及管底沉淀。
5.	在室温下将上清液再次离心，16,000 x g离心10min。
6.	将上清液转移至新管中，避免触及管底的沉淀。
7.	将处理后的得到的血浆分装为0.5ml/管，并储存于-80℃冰箱。


QIAzol 提取exRNA
----------------
1.	加入5倍体积的QIAzol lysis reagent. 涡旋振荡或者用枪头吹打混匀。
2.	室温（15-25 ℃）静置5 min.
3.	加入0.2 ml 氯仿/1 ml QIAzol lysis reagent , 上下颠倒，振荡混匀15s.
4.	室温静置2-3 min.
5.	离心12,000 xg； 15 min； 4 ℃.
6.	小心吸取上清水相转移至新的离心管中。切勿触碰白色中间层。
7.	加入1 ul 的DNase I (不用加buffer)。
8.	加入：3 M NaOAc(pH 5.3)     1/10 RPF
             Glycogen              1 ul
             Isopropanol(异丙醇)    >1 RPF
9.	涡旋振荡，彻底混匀。-20 ℃静置1h.
10.	离心16,000 xg；30 min； 4 ℃.
11.	小心弃去上清（残留少量异丙醇没有关系）。加入至少1 ml的75%乙醇（>2 RPF）清洗沉淀。( 75%乙醇用DNAse和RNAse free的UltraPure Distilled Water配制)
12.	离心16,000 xg；10 min； 4 ℃.
13.	小心弃去上清，切勿触及沉淀，室温干燥沉淀5-10 min.
14.	用合适体积的RNase-free water 溶解RNA.一般20ul足够。
15.	如有需要，加入Exi spike-in 1ul. 振荡混匀。

 	
zymo提取exRNA
----------
1.	将1mL血浆样本吸取至15mL管中，加入1mL Digestion Buffer，混匀。 
2.	加入配好的蛋白酶K 25μL，混匀，室温孵育2小时。 
3.	加入2mL Binding buffer，混匀。 
4.	加入8mL 95-100%乙醇，混匀。 
5.	将Filter Reservoir放入过滤柱Filter上，组装过滤装置。 
6.	将前述步骤获得的混合液转移至Reservoir管中，打开真空泵抽滤使混合液完全流过过滤柱，关闭真空泵，弃去Reservoir管。 
7.	加入600μL RNA prep buffer至过滤柱基质中，打开真空泵，使液体流过，关闭真空泵。 
8.	将过滤柱转移至一收集管中，12000 g 离心2mins除去残留液体。将过滤柱转移至另一收集管中。 
9.	加入200μL RNA Recovery Buffer，室温孵育3-5mins，12000 g 离心30s，保留滤液。 
10.	向滤液中加入300μL 95-100%乙醇，混合后转移至装有IC Column过滤柱中，放置在一干净收集中，12000 g离心30s。弃去滤液。 
11.	加入400μL RNA Prep Buffer，12000 g 离心30s，弃去滤液。 
12.	加入700μL RNA Wash Buffer，12000 g 离心30s，弃去滤液。 
13.	加入400μL RNA Wash Buffer，12000 g 离心2mins，将过滤柱转移至一无RNA酶的离心管中。 
14.	加入20μL超纯水至过滤柱基质中，室温孵育2mins，12000 g离心30s洗脱RNA。

建库 
--------
15.	使用NEBNext Multiplex Small RNA Library Prep Kit for Illumina。

分析 
--------
16.	从filezilla上下载测序数据。

17.	进行fastQC 
```
fastqc -t 4 /Share/home/heiyongzhen/output/Zymo-221_combined_R1.fastq.gz -o /Share/home/heiyongzhen/output/QC
```
18.	去掉低质量序列
```
cutadapt -u -52 ~/output/Zymo-221_combined_R1.fastq.gz -o ~/output/Zymo-221_R1_trimmed.fq 
```
19.	去接头序列
```
cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC -o ~/output/Zymo-221_R1_cutadapted.fastq ~/output/Zymo-221_R1_trimmed.fq
```
20.	fastQC验证 
```
fastqc -t 4 /Share/home/heiyongzhen/output/Zymo-221_R1_cutadapted.fastq -o /Share/home/heiyongzhen/output/QC
```
21.	去掉小于15nt的reads 
```
cutadapt -m 15 -o ~/output/Zymo-221_discarded.fq ~/output/Zymo-221_R1_cutadapted.fastq
```
22.	建立index。从miRbase，piRNABank，gencode，gtRNAdb等数据库中下载miRNA，piRNA，lncRNA，tRNA等序列文件，用bowtie建立index。 
```
bowtie-build ~/reference/bowtie2_index/03.miRbase_hsa.index/miRbase_hsa.fasta ~/apps/bowtie/indexes/miRNA
```
23.	匹配人类rRNA，保留不能匹配的reads 
```
bowtie -a -v 1 -m 10 –best –strata ~/apps/bowtie/indexes/rRNA -q ~/output/Zymo-221_discarded.fq –un ~/output/Zymo-221_R1_rRNA_removed.fq
```
24.	匹配人类基因组，保留能匹配的reads（此步不一定必须） 
```
bowtie -a -v 1 -m 10 –best –strata ~/apps/bowtie/indexes/hg19 -q ~/output/Zymo-221_R1_rRNA_removed.fq –al ~/output/Zymo-221_R1_reads_aligned.fq –un ~/output/Zymo-221_R1_reads_unaligned.fq
```
25.	平行匹配miRNA，lncRNA，mRNA，circRNA，piRNA，tRNA等。 
```
bowtie -v 1 -m 10 –best –strata ~/apps/bowtie/indexes/miRNA -q ~/output/Zymo-221_R1_reads_circrna_unaligned.fq –un ~/output/Zymo-221_R1_reads_mirna_unaligned.fq
```
