# biom5350-dcm-consensus
Question: Which genes are consistently differentially expressed in dilated cardiomyopathy (DCM) compared with non-failing hearts?

The data: public microarray datasets in the Gene Expression Omnibus (GEO): GSE5406(GPL96 Affymetrix Human Genome U133A Array) and GSE42955(GPL6244 Affymetrix Human Gene 1.0 ST Array)

The comparision: dilated cardiomyopathy group vs control(non-failing) group, GSE5406(out: 108 ischemic tissues, in: 86 idiopathic tissues + 16 control samples). GSE42955(out: 12 ischemic cardiomyopathy, in: 12 samples from dilated cardiomyopathy + 5 control samples)

How to reproduce it: run GSE5406_analysis.ipynb and GSE42955_analysis.ipynb then consensus.ipynb

The main result: 1 gene meets strict consensus: AASS (Entrez 10157), down in DCM in both studies. Its log2 fold changes are −0.470 in GSE5406 and −0.739 in GSE42955. Among the 9 genes significant in both studies, 7/9 (77.8%) change in the same direction.

Where the table: biom5350-dcm-consensus/results/tables/

AI use. Tool and model I used: GPT-6-luna, 12/03/2026, I used this tool for making a plan, analyzing the datasets, and further comparasion between two datasts.

Limitations and trust. Three short lists: I verified the log2 fold change, and I rerun 3 notebook by myself, the rest of the thing I believe what AI did
