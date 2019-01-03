  Now that we have built more and more collaboration with different hospitals, the Quality Control(QC) of plasma samples is very important. We will test plasma before use by the following steps: 

1. Plasma purity.
   The standart procedure to isolate plasma from blood is 2-step centrifuge: 1,900g 10min -> 16,000g 10min, then draw the suppernatant carefully. But some samples might remain cell residue in the plasma. So before RNA extraction, we have to cetrefuge the plasma again to remove cell residue.
2. RNA yield.
   In general, 200ul patients' plasma could extract > 10ng cfRNA(Qubit result). If your RNA yield is too low, might exist RNA degradation, which is not suitable for downstream experiment.
3. RNA length distribution.
   Most of the exRNA in plasma is 20-30nt small RNA or degraded fragments from long RNA(mRNA, lncRNA, etc). We test RNA length distribution by Agilent RNA 6000 pico chip(Novegene, about 1 week).
4. Marker genes test by qPCR.
   Extract cfRNA in 200ul plasma, reverse transcripted by 2 methods: 
* Small RNA, RT by miRcute Plus miRNA First-Strand cDNA Synthesis Kit, qPCR by miRcute Plus miRNA qPCR Detection Kit
(SYBR Green).
* Long RNA, RT by RevertAid First Strand cDNA Synthesis Kit(Thermo Fisher Scientific), qPCR by KAPA SYBR® FAST qPCR Master Mix Kit.
Test targets:

|Type|Name|Forward primer|Reverse primer|Note|Ref.|Max Cq|
|---|---|---|---|---|---|---|
|Small RNA |miR-15 | TAGCAGCACATCATGGTTTACA|- |Abundant in 2,763 plasma | Nature communication|41|
| Small RNA| miR-16|TAGCAGCACGTAAATATTGGCG | -|Abundant in 2,763 plasma | Nature communication|36|
|Small RNA |miR-21 |GCTTATCAGACTGATGTTG |- |Abundant in 2,763 plasma | Nature communication|35|
| Small RNA|miR-451a | ACCGTTACCATTACTGAGT|- | Abundant in 2,763 plasma | Nature communication|31|
|Small RNA |miR-486 |TCCTGTACTGAGCTGCCCCGAG | -| Abundant in 2,763 plasma | Nature communication|33|
|Small RNA |miR-1228 |AATGTGGGCGGGGGCAGGTGTGTG | -|Abundant in 2,763 plasma | Nature communication|36|
|Small RNA |hY4 | CCGATGGTAGTGGGTTATCAG| -| Abundant in 2,763 plasma | Nature communication|29|
| Long RNA| GAPDH| GAACGGGAAGCTTGTCATCAA|ATCGCCCCACTTGATTTTGG |Internal control | Nature 2018(Quake) |36|
| Long RNA| ACTB| CGCGAGAAGATGCCCAGATC| TCACCGGAGTCCATCACGA|Internal control | Nature 2018(Quake) |37|
| Long RNA| HULC| TCATGATGGAATTGGAGCCTT| CTCTTCCTGGCTTGCAGATTG| lncRNA biomarker for HCC, PAAD |Trends in cancer |37|
|Long RNA | MALAT1| AAAGCAAGGTCTCCCCACAAG| GGTCTGTGCTAGATCAAAAGGCA|lncRNA biomarker for HCC, PAAD | Trends in cancer|39|
