### Generate Read Count data from exome bam (.realign.recal.bam).

Use ExomeDepth (ED) and Panel.cnMOPS functions to generate read count data from case and control exome bams. Other Inputs are refFasta, exome.bed.

### ED:Calling CNVs from read count data. This step is accomplished by

1. Building a reference set. For each case exome(e.g. proband/sibling), use readCounts from ctrl parents except the proband/sibling's own parents.

2. Call CNVs in case by comparing against the reference aggregate set from 1.

3. Rank CNVs by confidence level (Bayes Factor).

`scripts/exomeDepthAnalysis.R -k <exomeKit> -g <gender> -m <tsvFileProbandMapToParentsFamily> -a <txtFileOfCase> -b <txtFileOfCtrl> -c <pathToCtrlAndCaseReadCtRDS> -f <startIndexOfCase> -t <stopIndexOfCase>`

e.g.

`scripts/exomeDepthAnalysis.R -k IDTERPv1 -g mixed -a mixed.cases.chgvid.txt -b mixed.ctrl.chgvid.txt -m mixed.ProbandOrSiblingMapParents.txt -c counts.IDT_CMA.final.rds -f 1 -t 58`

The output will be ranked cnv calls .csv files, .rds files.

### panelcnMOPS:Calling CNVs from read count data.

1. A reference set is created as in ED, however we used same all control parents for each case exome.

`scripts/panelcnMOPSAnalysis_rw150_case_control_opt.R -k <exomeKit> -g <gender> -a <txtFileOfCaseRDAPaths> -b <txtFileOfCtrlRDAPaths> -f <startIndexOfCase> -t <stopIndexOfCase>`

e.g.

`scripts/panelcnMOPSAnalysis_rw150_case_control_opt.R -k IDTERPv1 -g mixed -a casesRDAPath.mixed.txt -b ctrlRDAPath.mixed.txt -f 1 -t 58`

Output are 2 result .rds files (list, **table**), poorQualExons.RDS, .log files 

Note: Cases are run with matched gender & mixed gender for ED and panelCNMOPs callers



### Innerjoin and OuterJoin of ED outerJoin & panelcnMOPs outerJoin


1. Outer Join of mixed and gender matched ED. (.csv)

2. Outer Join of mixed and gender matched panelCNMOPs.(.csv)

3. **InnerJoin** and OuterJoin of output csv of step1 & step2.

e.g. 

`scripts/joinpanelCNMOPSandED.v2.R -g M -m /nfs/seqscratch12/am5153/SV_WES/panelcnMOPS/LOGS_2/resulttable_IDTERPv1_mixed_samples_1_50_0.985_50_quant_quant_del058_rw150.Rds -a /nfs/seqscratch12/am5153/SV_WES/panelcnMOPS/LOGS_2/resulttable_IDTERPv1_M_samples_1_32_0.985_50_quant_quant_del058_rw150.Rds -b ED.mixed.txt -c ED.male.txt -f 1 -t 32`


### Convert InnerJoinEDAndcnMOPS.csv to .bed 

The output .bed would be used as input to AnnotSV for functional annotation of SVs, ACMG rank, and SV freq in external dbase.



/nfs/seqscratch12/am5153/SV_WES/scripts/createAnnotSvInput.R -i <txtFileofPathToInnerJoinCSVs> -f 1 -t 50

e.g.

`/nfs/seqscratch12/am5153/SV_WES/scripts/createAnnotSvInput.R -i pathToInnerJoin.coschiz.txt -f 1 -t 50`

### Convert InnerJoinEDAndcnMOPS.bed to InnerJoinEDAndcnMOPS.vcf (dummy vcf)

Needed for SURVIVOR (or other similar tool) merging across a cohort of case vcf to create a multisample exomeSV VCF.

e.g.

`python3.6 bedToVCF.py coschiz436501.167407.innerJoin.bed`

output coschiz436501.167407.innerJoin.del.vcf and coschiz436501.167407.innerJoin.dup.vcf

### SURVIVOR merge across a cohort of case dummy vcf 

e.g.

`bash survivor_merge.sh list.dup.vcf.end500.36.txt coschiz.dup.36`

### Frequency Filter for finding RareSVs across multisample vcf.gz

output filtered-multisample.vcf.gz

### AnnotSV

1. InnerJoinEDAndcnMOPS.bed  would be used as input to AnnotSV for functional annotation of SVs, ACMG rank, and SV freq in external dbase.

2. filtered-multisample.vcf.gz is annotated with AnnotSV.

### Curation of Pathogenic SV and visualisation

`scripts/PlotSVFromED.R -i <tsvFileOfSVIntervalsAndPathToED.rds> -f <startIndex> -t <endIndex>`

e.g.

`scripts/PlotSVFromED.R -i ../plotSV.family.coschiz.3.txt -f 1 -t 24`








