Welcome to Neat-Proteomics Tutorial

## General

It is assumed that the initial analysis of the Mas-spec proteomics profiling data was done with MaxQuant (result file: proteinGroups.txt), or that the analysis was done with DIA-NN (result file: report...pg_matrix.tsv).

In addition to the proteinGroups.txt file, the user has to provide three files related to the samples:
1. Mapping between sample names (or IDs) as they will appear in the current analysis and the sample names as they are indicated in the proteinGroups.txt file.
2. Experiment design (sample meta-data), specifying the different ways samples can be grouped according to biological and batch effects.
3. Contrasts, specifying which comparisons to carry out among sample groups.

Gene and functional annotation should be prepared once per organism, or, in the case of an organism without a known genome, once per _de-novo_ transcriptome assembly.

Each proteomics project will have its own directory, and the user may run several rounds of analyses on the same project. The results of each round will be stored in a dedicated subdirectory.

## Preparations

### Functional annotation

Functional annotation is used for gene ontology (GO) and KEGG enrichment analyses.

Prepare the gene annotation once per organism (but update it from time to time) or once per transcriptome assembly.
You may prepare the annotation in a separate directory, and then copy the results to a subdirectory in the project directory. 

Scripts for preparing the annotation files are available in the [Neat_Annotation](https://github.com/veredcc/Neat_Annotation) GitHub repository. Alternatively, you may prepare the files on your own. The important thing is that the .tab files, which are required for GO and KEGG enrichment analyses, will have the following format:

KEGG_pathway2gene.tab
```
v1	index
path:hsa00010	A0A024R0Y5
path:hsa00010	A0A384MTT2
path:hsa00010	A0A384NPN7
path:hsa00010	A6NNW6
```
KEGG_pathway2name.tab
```
pathway	info
path:hsa00010	Glycolysis / Gluconeogenesis
path:hsa00020	Citrate cycle (TCA cycle)
path:hsa00030	Pentose phosphate pathway
path:hsa00040	Pentose and glucuronate interconversions
```
GO2gene_BP.tab, GO2gene_MF.tab, GO2gene_CC.ta.
```
GO	Gene
GO:0000002	O60313
GO:0000002	P04637
GO:0000002	P09874
GO:0000002	P12235
```
GO2name_BP.tab, GO2name_MF.tab, GO2name_CC.tab
```
GO	Term
GO:0000001	mitochondrion inheritance
GO:0000002	mitochondrial genome maintenance
GO:0000003	reproduction
GO:0000011	vacuole inheritance
```
### Create a directory for the project

For each project, create a directory containing:
* proteinGroups.txt file from MaxQuant or pg_matrix file from DIA-NN.
* A subdirectory (e.g. "Func_annot_data") with the functional annotation data 
* The R scripts Neat_proteomics_1.0.Rmd, Functions_for_Neat_proteomics_1.0.Rmd, Functions_for_clustering_and_enrichment_1.0 and Global_parameters.R
* Files describing the experiment and the required analysis as in the examples below:
1. Mapping between original sample names and the names that will be used in the current analysis (e.g. "Samples.txt")
```
SampleID	Sample_orig_name
CTL.1	BS_CTL1_020323
CTL.2	BS_CTL2_020323
Treat20.2	BS_Treat20-2_020323
CTL.5	S_19086_ctl_5_03082023_230804204025
CTL.3	S_19086_ctl3_03082023_230804143520
Treat20.3	S_19086_Treat20-3_03082023
Treat20.5	S_19086_Treat20-5_03082023_230804173752
```
2. Experiment design (e.g. "Experiment_design.txt")
```
SampleID	Batch	Condition
CTL.1	A	Control
CTL.2	A	Control
CTL.5	B	Control
CTL.3	B	Control
Treat20.2	A	Treat20
Treat20.3	B	Treat20
Treat20.5	B	Treat20
```
The first column should be called "SampleID" and the data should match the sample names in the Samples.txt file. The other columns (one ore more) may contain any sample meta-data you like, such as biological groups, batches, patient IDs etc.

3. Contrasts (e.g. "Contrasts.txt")
```
Contrast_name	Factor	Numerator	Denominator
Treat20.vs.Control	Condition	Treat20	Control
```
Contrast_name may be any name you choose for the contrast. Factor should match the relevant column name from the experiment design file. Numerator and Denominator should match values (e.g. biological groups) in that factor column. Any number of contrasts may be specified, each contrast in a separate line.

## Specify analysis-specific parameters

Edit the script "Global_parameters.R" to specify the specific parameters and input files for the current round of analysis. It is recommended to use the "outline" feature in R studio to navigate through the script sections.

For each round of analysis, you may create a new "Global_parameters.R" file. Give it a new file name, and make sure that the Neat_RNA-Seq_1.0.Rmd script uses the new name in the `source ("Global_parameters_filename.R")` command.

It is recommended that the `project_name` parameter is the same in all analysis rounds in the current project and the `analysis_round` parameter specifies a unique name for the current analysis (for example, "01", "02.wo_sample_CTL.3", "03.with_batch_correction", etc.). The other parameters are explained within the script.

Different analysis rounds may use different Experiment design or Contrasts files, therefore you may rename these files in each round, and specify the name in the "Input files and directories" section of the "Global_parameters.R" script.

The results of each analysis round will be written to a subdirectory whose name is composed of the "project_name" and "analysis_round" parameters.

## Execute analysis

Analysis is executed using the Neat_proteomics_1.0.Rmd script. It is recommended to run the analysis chunk by chunk, while ignoring irrelevant chunks. This also allows you to evaluate the QA visualizations and the analysis results on the go, modify the script or the parameters accordingly, and rerun new rounds until you are satisfied with the results.

Use the "outline" feature in R studio to easily navigate through the script sections.

