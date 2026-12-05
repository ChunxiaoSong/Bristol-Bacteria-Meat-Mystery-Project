# Bristol-Bacteria-Meat-Mystery-Project
## Introduction
There have been a number of cases of severe food poisoning in Bristol city centre, and the victims have predominantly been university students, and all have reported eating late-night fast-food meat products. The case has been referred to the UK Health Security Agency (UKHSA) for investigation. To recover useful biological information, the Environmental Health team at the local authority has collected meat samples from several food outlets, and isolated bacteria from them; the laboratory has sequenced an unidentified protein-coding region from each bacterial isolate, and quality-trimmed the reads, then provided the resulting FASTA files (organised in one directory per food outlet, haven't been annotated). Our task is to determine what biological information can be recovered from these sequences. This project conducted multiple analyses toward the sequences, such as sequence clustering, ORF prediction and translation, sequence similarity searches, multiple sequence alignment and phylogenetic analysis, then integrated the evidences to conclude the possible bacteria distribution in the food outlets. As a result, this project found that Staphylococcus-associated bacteria were detected exclusively in outlets sample 1 and 2, and Lactiplantibacillus- and Brachybacterium-associated bacteria were detected in all of outlets. Similarly, Micrococcus- and Bifidobacterium-associated bacteria were detected in most of outlets. The scripts used in this project are written in Bash, R, and Python, and all of the files and codes related to each stage are organized in the folders named after the purposes of each step.

## Methods
### 1. Data preparation
In this stage, sequence identifiers were modified to retain outlet information, and the sequences were combined into a single dataset. Codes are written in Bash.

#### Copy the FASTA files from the outlet directories into a single working directory.
```bash
ssh -X username@bp1-login.acrc.bris.ac.uk
cd $WORK
mkdir Bristol_Bacteria_Meat_Mystery
scp "PATH/sequences_by_outlet.zip" username@bp1-login.acrc.bris.ac.uk:/user/work/username/Bristol_Bacteria_Meat_Mystery/
cd $WORK/Bristol_Bacteria_Meat_Mystery
unzip sequences_by_outlet.zip
```
#### inspect one of the fasta files to check the format.
```bash
head sequences_by_outlet/outlet_01/seq013.fasta
```
>seq013
TTGGCCGGTCAAGTTGTCCAATATGGAAGACATCGTAAACGTAGAAATTACGCGAGAATTTCAGAAGTAT
TAGAATTACCAAACTTAATAGAAATTCAAACTAAGTCTTACGAGTGGTTCCTAAGAGAAGGTTTAATCGA
AATGTTTAGAGACATTTCTCCAATTGAAGATTTTACTGGTAATTTGTCATTAGAGTTCGTGGATTACCGT
TTAGGAGAACCAAAATATGATTTAGAAGAATCTAAAAACCGTGATGCTACTTACGCTGCACCACTTCGTG
TAAAAGTTCGTCTAATCATAAAAGAAACAGGAGAAGTTAAAGAACAAGAAGTCTTTATGGGCGATTTCCC
ATTAATGACCGATACAGGTACGTTCGTGATCAATGGTGCAGAACGTGTAATCGTATCTCAACTAGTCCGT
TCACCATCCGTTTATTTCAATGAAAAAATCGACAAAAATGGTCGTGAAAACTATGATGCAACCATTATTC
CAAACCGTGGGGCATGGTTAGAATATGAAACAGATGCTAAAGATGTTGTATACGTACGGATTGATAGGAC
ACGTAAACTACCATTAACCGTATTGTTACGTGCTCTAGGTTTCTCAAGCGACCAAGAAATTGTTGACCTG
#### combine all of the 100 sequences to all_sequences.fasta and add the outlet name to each sequence header.
```bash
./catSEQUENCE.sh
```
#### check result by checking the number of lines in all_sequences.fasta.
```bash
wc -l all_sequences.fasta
```
#### copy the FASTA files from the working directory to local computer for further analysis.
```bash
scp username@bp1-login.acrc.bris.ac.uk:/user/work/username/Bristol_Bacteria_Meat_Mystery/all_sequences.fasta "PATH/" 
```

### 2. Groups identification and representatives selection
In this stage, Sequence Groups Identification and Representative Sequences Selection.Rmd is used to investigate the relationships among the DNA sequences and determine how many distinct sequence groups are represented. Steps are as follows:

####  •	Calculate pairwise distances between sequences. Both raw sequence distances and Jukes–Cantor model (JC69) distances are calculated.
####  •	Perform principal coordinates analysis (PCoA) to explore the structure of the dataset.
####  •	Plot the PCoA results, colouring points by food outlet.
####  •	Use k-means clustering to assign sequences to groups. The primary k-means value (4) is estimated from the distribution of points in PCoA plot.
####  •	Use silhouette analysis to assess the clustering and help determine an appropriate number of groups. The optimized k-means value is 5.
####  •	Produce a second PCoA plot, colouring points by inferred sequence group.
####  •	Compare the distribution of these groups with the food outlet information and justify clustering choice.
####  •	Select one representative sequence from each group for detailed analysis. Sequences that are genetically closest with other sequences in its cluster (with the smallest distance to others) are selected as representatives.
####  •	Selected representatives are saved in representative_sequences.fasta.

### 3. ORFs prediction and translation
In this stage, plausible open reading frames (ORFs) in each representative sequence are identified, the most appropriate ORFs are selected, and the DNA sequences are translated to protein sequences in ORFs prediction and translation.ipynb.

Parameter settings for identifing and selecting ORFs are as follows:
1. Minimal ORF length is 75 nt;
2. Genetic code is 11 - bacteria;
3. Accept any sense codon as a start codon due to possible sequencing errors;
4. Ignore nested ORFs;
5. All three possible reading frames and two possible directions are considered;
6. The longest ORF for each representative sequence are selected as the most appropriate ORF.

Translated protein sequences are saved in translated.fas.

### 4. Bacterial taxa investigation
In this stage, the translated proteins were searched against the non-redundant (NR) protein database using NIH BLASTP. Steps are as follows:

####  •	Identify the protein encoded by the sequences and summarise the evidence supporting identification.
####  •	Select four appropriate reference sequences for each representative sequence, aiming to include taxonomic breadth where possible. Sequence similarity, taxonomic identity and annotation are considered when selecting reference sequences.
####  •	Choose an appropriate outgroup for the whole dataset. A DNA-directed RNA polymerase subunit beta (RpoB) sequence from Fusobacteriati group is selected as outgroup because all of the five representatives are probably from Bacillati group.

The settings, inputs and outcomes of BLASTP, as well as the reference sequences and outgroup are recorded in BLASTP file. The orignial reference sequences for each representative are saved in txt files, and catREFERENCE.py is used to save all reference sequences in a fasta file (output file is all_reference_sequences.fasta). Outgroup sequence is saved in outgroup.faa.

### 5. Multiple Sequences Alignment
In this stage, a multiple sequence alignment containing 5 representative sequences, 20 selected reference sequences and 1 outgroup is constructed in Multiple Sequence Alignment.Rmd. Steps are as follows:

####  •	All sequences are combined together in a dataset to facilitate the further phylogenetic analysis.
####  •	Perform Multiple Sequence Alignment using ClustalW through the R msa package.
####  •	Alignment quality is visualized and alignments are saved in bacteria_alignment.rds.

### 6. Phylogenetic analysis
In this stage, phylogenetic trees are estimated using different models (JTT and LG) and methods (distance and Maximum-likelihood) while the outgroup is used to root the trees. The optimized tree is selected by comparing the AIC values of different models. Steps are as follows:

####  •	Calculate pairwise protein sequence distances using Jones-Taylor-Thornton (JTT) model, an unconstrained, reference model.
####  •	Estimate a neighbour-joining tree as an initial phylogenetic hypothesis, rooted using the selected outgroup. 
####  •	Perform Maximum-likelihood phylogenetic inference using the JTT and Le-Gascuel (LG) models.
####  •	Compared models using AIC value. The LG model is preferred as the result.
####  •	Estimate the support for the edges in the LG tree and plot the result, labeling tips with bootstrap support values.
####  •	Interpret the phylogenetic tree using bootstrap support values.
####  •	Relate findings to the food outlets.
####  •	Discuss the strength of the evidence and limitations in analysis.

## Results

### 1. Five bacterial sequence groups

K-means clustering identified five distinct sequence groups among the 100 sequences.

| Cluster | Sequences | Inferred bacterial genus |
|---------|-----------|--------------------------|
| Group 1 | 22 | *Micrococcus* |
| Group 2 | 17 | *Bifidobacterium* |
| Group 3 | 22 | *Lactiplantibacillus* |
| Group 4 | 17 | *Staphylococcus* |
| Group 5 | 22 | *Brachybacterium* |

### 2. Protein identification

BLASTP identified all five representative proteins as homologues of DNA-directed RNA polymerase subunit beta (RpoB).

| Representative | Closely associated reference taxon |
|----------------|------------------------------------|
| `outlet_05_seq033` | *Micrococcus luteus* |
| `outlet_02_seq053` | *Bifidobacterium longum* |
| `outlet_08_seq092` | *Lactiplantibacillus plantarum* |
| `outlet_01_seq068` | *Staphylococcus aureus* / closely related *Staphylococcus* |
| `outlet_05_seq074` | *Brachybacterium alimentarium* |

The selected BLASTP references showed 95.01–99.92% amino acid identity and 100% query coverage.

### 3. Phylogenetic relationships

The phylogenetic tree recovered five groups broadly consistent with the BLASTP-based taxonomic associations.

The LG substitution model provided a better fit to the protein alignment than JTT, with an AIC approximately 145 units lower under the models compared.

Bootstrap analysis revealed strong support for several genus-associated clades, although some relationships among closely related reference sequences were less well resolved.

This distinction suggests greater confidence in the broader taxonomic placements than in some species- or strain-level relationships.

### 4. Distribution across food outlets

The distribution of the five inferred sequence groups differed among the eight food outlets.

| Outlet | Micrococcus | Bifidobacterium | Lactiplantibacillus | Staphylococcus | Brachybacterium |
|--------|-------------|-----------------|---------------------|----------------|-----------------|
| 01 | 3 | 0 | 2 | 9 | 1 |
| 02 | 1 | 4 | 1 | 8 | 1 |
| 03 | 6 | 0 | 2 | 0 | 4 |
| 04 | 2 | 2 | 3 | 0 | 1 |
| 05 | 5 | 2 | 3 | 0 | 5 |
| 06 | 2 | 2 | 4 | 0 | 3 |
| 07 | 0 | 4 | 5 | 0 | 3 |
| 08 | 3 | 3 | 2 | 0 | 4 |

Notable patterns include:

- The *Staphylococcus*-associated group was observed only in outlets 01 and 02, with 9 and 8 sequences, respectively.
- The *Lactiplantibacillus*- and *Brachybacterium*-associated groups were detected in all eight outlets.
- Outlet 02 contained sequences from all five groups.
- Outlets 03 and 07 contained sequences from three groups.
- Several food outlets contained multiple genetically distinct bacterial sequence groups.

## Discussion
The evidences from sequence clustering, BLASTP results and phylogenetic analysis showed high consistency in supporting the bacterial distribution among food outlets. BLASTP identified DNA-directed RNA polymerase subunit beta (RpoB) homologues with high amino acid sequence identities (95.01–99.92%) and 100% query coverage among the selected reference sequences. Furthermore, the phylogenetic tree placed the five representative sequences within groups associated with Micrococcus, Bifidobacterium, Lactiplantibacillus, Staphylococcus and Brachybacterium with high bootstrap support values, supporting their possible taxonomic identification. For instance, selected clades containing the Micrococcus-, Staphylococcus- and Brachybacterium-associated representatives received strong support (100%). Although certain internal relationships within the Bifidobacterium and Lactiplantibacillus groups received lower support (43% and 63%, respectively), the broader genus-level groupings were more strongly supported. The five bacteria groups were also consist with the optimized number of clusters obtained through silhouette analysis. Furthermore, all homologues of each representative identified by BLASTP searches against the NCBI non-redundant (NR) protein database were restricted to a single bacterial group, supporting the results of sequence clustering.

However, limitations in this analysis should also be considered. First, the selected most appropriate ORF for each representative are identical with the representative sequence itself, which might due to the quality-trimming of reads in laboratory. Therefore, the reliability of BLASTP results is based on the correctness of pre-process of sequences, such as quality-trimming. Second, the reference sequences were selected to include taxonomic breadth, while the relationships between the reference sequences and the representatives were not equally close, resulting in bootstrap support value differences in phylogenetic clades. Also, the bootstrap analysis used 100 replicates, which provided preliminary support estimates, while more replicates might make the estimated tree more reliable. Third, although the LG model showed a better AIC value than JTT model, there might be more suitable models fitting the data. Finally, the distribution of bacterial sequence groups among food outlets was concluded based on the sequence counts in each outlet, which may not accurately reflect the abundance or complete distribution of bacterial taxa if the sampling process was not randomly conducted.

Overall, the agreement among sequence clustering, BLASTP identification and phylogenetic analysis provides substantial evidence for five genetically distinct bacterial sequence groups with different distributions across food outlets. However, the inferred taxonomic identities and outlet-associated patterns should remain provisional, and further genomic, microbiological and epidemiological evidence would be required to confirm species identities or establish potential sources of contamination.

## Conclusion
This project identified five genetically distinct groups of bacterial protein-coding sequences associated with Micrococcus, Bifidobacterium, Lactiplantibacillus, Staphylococcus and Brachybacterium. The combination of exploratory clustering, protein homology searches and phylogenetic analysis provided mutually consistent evidence for these provisional bacterial assignments. Different sequence-group distributions were observed among the eight food outlets, particularly the restricted occurrence of the Staphylococcus-associated group in outlets 01 and 02.
