### Generate Read Count data from exome bam (.realign.recal.bam).

Use ExomeDepth (ED) and Panel.cnMOPS functions to generate read count data from case and control exome bams. Other Inputs are refFasta, exome.bed.

### ED:Calling CNVs from read count data. This step is accomplished by

1. Building a reference set. For each case exome(e.g. proband/sibling), use readCounts from ctrl parents except the proband/sibling's own parents.

2. Call CNVs in case by comparing against the reference aggregate set from 1.

3. Rank CNVs by confidence level (Bayes Factor).

`scripts/exomeDepthAnalysis.R -k <exomeKit> -g <gender> -m <tsvFileProbandMapToParentsFamily> -a <txtFileOfCase> -b <txtFileOfCtrl> -c <pathToCtrlAndCaseReadCtRDS> <-f <startIndexOfCase> -t <stopIndexOfCase>`

e.g.

`scripts/exomeDepthAnalysis.R -k IDTERPv1 -g mixed -a mixed.cases.chgvid.txt -b mixed.ctrl.chgvid.txt -m mixed.ProbandOrSiblingMapParents.txt -c counts.IDT_CMA.final.rds -f 1 -t 58`