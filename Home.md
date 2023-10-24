# Fusion Transcript Simulation Toolkit

## Fusion and RNA-Seq Simulation Leveraging RSEM

The Fusion Transcript Simulation Toolkit can be used to generate a set of fusion transcripts between coding genes by randomly selecting pairs of reference gene annotations and fusing an exon from the first partner to an exon from the second partner.  Exons are required to have consensus splice sites, and each gene can be used only once as a fusion partner in the simulation.   Simulated RNA-Seq reads are generated for fusion transcripts by leveraging the RSEM software and an expression profile based on a genuine RNA-Seq data set.

The following software are required in addition to the scripts provided here:

* [RSEM](http://deweylab.github.io/RSEM/)
* [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki)
* [Bowtie-1](http://bowtie-bio.sourceforge.net/index.shtml)

For additional genome resource data, an Hg19 reference data bundle is available as [Hg19_CTAT_resource_lib.tar.gz](https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/Hg19_CTAT_resource_lib.tar.gz).

### Generate fusions between coding exons of randomly selected pairs of genes

The following will generate a set of 100 fusion transcripts, based on the gff3-formatted gencode v19 annotation file provided (see RESOURCES/ subdirectory) and the Hg19 reference genome sequence.

    FusionTranscriptSimulator RESOURCES/gencode.v19.annotation.gff3 Hg19.fa 100 > chims.fasta

An example fusion transcript:


```
>APOM|ENSG00000204444.6--SLC16A5|ENSG00000170190.11 APOM|ENST00000375918.2--SLC16A5|ENST00000578376.1 chr6:31620193-31620328,31624249-31624403,31625002-31625075,31625157-31625255[+] chr17:73089684-73089930,73094133-73094276,73096102-73096911,73100065-73100275[+] FusedAt:464
CCCCAAACCTGCCACCGACGGCCACTTCCGTTTCCCCGATAGTATTTGGGGATCTCGAAGCGATACTTCCGGCTCCCCCCAGGTCCCCAAGCTTTACTTTTGTGGGGCACGACGAGAAAGTCCGCAGCCCCAAACATTCCCAGAGGTCCACTTGGGCCAGTGGTACTTTATCGCAGGGGCAGCTCCCACCAAGGAGGAGTTGGCAACTTTTGACCCTGTGGACAACATTGTCTTCAATATGGCTGCTGGCTCTGCCCCGATGCAGCTCCACCTTCGTGCTACCATCCGCATGAAAGATGGGCTCTGTGTGCCCCGGAAATGGATCTACCACCTGACTGAAGGGAGCACAGATCTCAGAACTGAAGGCCGCCCTGACATGAAGACTGAGCTCTTTTCCAGCTCATGCCCAGGTGGAATCATGCTGAATGAGACAGGCCAGGGTTACCAGCGCTTTCTCCTCTACAgcagcagccacattggcagtgaggccgtggcagcgtcggcagcagaggatgccccaggccctggagcgtgcagatggcagctgggcctgggtggtgctgctggccaccatggtgacccagggcctcaccctgggcttccccacgtgtatcggcatcttcttcactgaattgcaatgggagttccaggccagcaacagcgagacctcttggttcccctccatcctcacggctgtgctccacatggcagggcccctgtgcagcatcctggtgggacgcttcggctgccgagtgaccgtgatgctggggggcgtgctggccagcctgggcatggtggccagctccttctctcacaacctcagccagctctacttcacagcaggattcatcacaggcctgggcatgtgcttcagcttccagtcaagcatcacggtgctgggcttctactttgtccgccggcgggtgctggccaacgcgctggcctcgatgggcgtctccctgggcatcaccctctggccgctgctctcccgctaccttctggagaacctgggctggaggggtaccttccttgtcttcggcgggatctttctccactgctgcatctgcggggccatcataaggcctgtggccaccagtgtggcccctgagaccaaagaatgtcccccgccacctcccgagacacctgcacttggctgcctggctgcatgcggccggaccatccagcgccacctggccttcgacatcctgcggcacaacacaggctactgcgtgtacatactgggtgtgatgtggtccgtcctgggcttcccactgccacaagtcttcctggtgccatatgccatgtggcacagcgtggacgagcagcaggcagccctcctcatctccatcatcggcttcagcaacatcttcctgaggcccctagccgggctgatggcaggacggccggcctttgctagccaccgcaagtacctgttcagcctggcactcctgctcaatgggctcactaacctggtgtgtgcggcatcaggtgacttctgggtgctcgtgggctactgcctggcgtacagcgtgtccatgagtggcatcggcgccctcatcttccaggttctcatggacatcgtccccatggatcagttccccagagccctgggactcttcactgtcctggacggccttgctttcctcatctccccaccactggccgggttgctcctggacgccaccaacaactttagctatgttttctacatgtccagcttcttcctcatctcagctgccctcttcatgggtggcagcttctacgccctgcagaagaaggagcaaggcaagcaggctgtcgcggcggatgccctggagcgggatcttttcttggaagccaaagacggtcctgggaagcaacggtcccctgagatcat
```

The fusion pair info is provided in the header, and the sequences of the transcripts that are derived from each of the fusion partners are provided in a different case (upper vs. lower).


### Combine fusion transcripts with reference cDNAs

Before we can simulate RNA-Seq reads, we need to combine the simulated fusion transcripts with a reference cDNA fasta file containing the 'normal' transcript sequences:

    cat chims.fa ref_trans.cdna > combined.transcripts.fasta

## Quantify transcripts based on a genuine RNA-Seq data set

Now run RSEM using a utility included in the Trinity software package like so:

       $TRINITY_HOME/util/align_and_estimate_abundance.pl \
                    --transcripts combined.transcripts.fasta \
                    --est_method RSEM \
                    --aln_method bowtie \
                    --prep_reference \
                    --seqType fq \
                    --left rnaseq_1.fastq.gz \
                    --right rnaseq_2.fastq.gz \
                    --output_dir RSEM_outdir

>Use your own fastq files in the above that have the read length and sequence quality characteristics that will serve the basis for modeling the simulated reads.

### Simulate a broad range of expression levels for the fusion transcripts

Using the RSEM estimated abundances as a guide, we'll adjust the expression levels for the fusion transcripts, assigning them expression values that span a broad range from lowly to highly expressed.

      simulate_fusion_trans_expr_vals.pl \
           RSEM_outdir/RSEM.isoforms.results \
           combined_transcripts.fasta \
        > target.forSimulation.RSEM.isoforms.results

The 'target.forSimulation.RSEM.isoforms.results' file now contains our targeted expression levels for simulated RNA-Seq data.

## Simulate RNA-Seq reads using RSEM

Run the following tool included in the RSEM package to simulate reads.  In this case, we simulate 30M paired-end reads.

         rsem-simulate-reads combined.transcripts.fasta.RSEM \
                              RSEM_outdir/RSEM.stat/RSEM.model \
                              target.forSimulation.RSEM.isoforms.results\
                              0.01  30000000  sim_reads


Now you have simulated fusion transcripts and simulated RNA-Seq reads.

### Rename read names according to target transcripts

This step will make it easier for you to track where each read was derived.

     util/rename_fq_reads_by_target_trans_acc.direct.pl combined.transcripts.fasta.RSEM.idx.fa sim_reads_1.fq sim_reads_2.fq

and this will generate files: sim_reads_1.fq.renamed.fq and sim_reads_2.fq.renamed.fq, which now include the actual targeted transcript identifier within the name of the read - along with info about the position where the read was derived (see RSEM [rsem-simulate-reads documentation](https://deweylab.github.io/RSEM/README.html#simulation) for more info).

An example few records of the updated fastq files is as follows:

    @RPL10|ENST00000436473.1:0_0_150884_121_369/1
    TGCCGAGGTGTCCCTGATGCCAAGATCCGAATTTTTNACCTGGGNCGGATTAAGACTAACTTGGAGGAGTTTACGCTTTGTGGCAACACGGTGTCAGATGA
    +
    @FBCCCFFDCCCA########################################################################################
    @MT-CO3|ENST00000362079.2:1_1_96525_560_211/1
    CAGGTGGTGTGTGGTGGCCTTGGTATGTGCTTTCTCGTGTTACATCGCGCCACCATTGGTATATGGTTAGTGTGTTGGTTAGTAGGCCTAGTATGAGGAGC
    +
    CDDFA>@@FCDDB9<DDDDDBDDDHHHGHJJJJIJJGGE<?AFFFEEDDEDDDDDDAHEHHHEEEFFHHIIIJJJJIIJJJJJIIEEDFHGGIJJJJHHA<
    @CTC-444N24.11|ENST00000593427.1:2_0_40629_3183_134/1
    GAAACTCTCATCTTTATAAAAAGTAATATTAAAATTTTTAAAAGTGTATAAACTGTAAAGTATATTTTACTGGTGTTTTCTTCCTTATTCCTACTTGTCAG
    +
    @>)<;6;05A:CBDDDDCGDDDDD;9?DDC>AAHBF*:?C(;<?DD:CDB>?>>@?@7?97?CC<;;7<?FFHFBC?99@@A>CCFFIJGIIIGBCCHGGI



## Fusion and RNA-seq simulation using wgsim-trans

We developed another fusion and RNA-seq simulator for evaluating [FusionInspector](https://github.com/FusionInspector/FusionInspector/wiki), focused on examining capture of evidence reads supporting the fusion transcript and those reads that support the unfused fusion partners. This system leverages [wgsim-trans](https://github.com/trinityrnaseq/wgsim-trans) for simulating RNA-seq reads from target transcript sequences.

Fusion transcripts are first simulated using:

```
FusionSimulatorToolkit/FusionTranscriptSimulator.include_unfused.pl --num_chimeras 100 --out_prefix sim_fusions_100cnt
```

>Note, the above assumes you have a [CTAT genome library](https://github.com/STAR-Fusion/STAR-Fusion/wiki/STAR-Fusion-release-and-CTAT-Genome-Lib-Compatibility-Matrix) installed for use with either STAR-Fusion or FusionInspector and the env var CTAT_GENOME_LIB set to its path.

The above simulates fusions and also includes the fusion partner unfused cDNA sequences, all to be used as targets for simulating RNA-seq.  Two output files are generated:

```
sim_fusions_100cnt.fasta : fusion transcripts and unfused fusion partner transcripts
sim_fusions_100cnt.fusion_list  :  the list of fusion pairs (can be used as input to FusionInspector)
```

Reads are then simulated leveraging wgsim-trans like so:


```
# For paired-end reads:
FusionSimulatorToolkit/util/sim_and_extract_brkpt_supporting_n_refuting_reads.PairedEnd.pl ../sim_fusions_100cnt.fasta r70PE 70

# For single-end reads:
 /home/unix/bhaas/GITHUB/CTAT_FUSIONS/FusionSimulatorToolkit/util/sim_and_extract_brkpt_supporting_n_refuting_reads.SingleEnd.pl ../../sim_fusions_100cnt.fasta r70SE 70
```
>parameters include output prefix 'r70[PS]E' or whatever you'd like to use, and the length of the reads to simulate.
>wgsim-trans simulates reads for each transcript according to a random level of coverage from 1x to 100x

Outputs include the fastq files and a 'r70[PS]E.frag_stats' file. Reads are limited to fusion evidence or counter-evidence (supporting either the unfused partners), and the frag_stats file indicates the counts of corresponding read types.  For example:

```
fusion_name                                                split  spanning  left_gene                     counter_left  right_gene                      counter_right
RGS19|ENSG00000171700.12--ARHGAP39|ENSG00000147799.10      6      20        RGS19|ENSG00000171700.12      260           ARHGAP39|ENSG00000147799.10     72
CHST9|ENSG00000154080.11--PRSS57|ENSG00000185198.10        3      264       CHST9|ENSG00000154080.11      185           PRSS57|ENSG00000185198.10       289
ARX|ENSG00000004848.6--BTG1|ENSG00000133639.4              37     179       ARX|ENSG00000004848.6         95            BTG1|ENSG00000133639.4          101
ABHD17C|ENSG00000136379.10--ATP8B1|ENSG00000081923.9       24     111       ABHD17C|ENSG00000136379.10    452           ATP8B1|ENSG00000081923.9        369
FLG2|ENSG00000143520.6--ZBTB8A|ENSG00000160062.13          41     102       FLG2|ENSG00000143520.6        165           ZBTB8A|ENSG00000160062.13       297
IL36G|ENSG00000136688.9--LSM4|ENSG00000130520.9            22     130       IL36G|ENSG00000136688.9       126           LSM4|ENSG00000130520.9          11
TRIM49D2|ENSG00000233802.7--FAM120A|ENSG00000048828.15     64     180       TRIM49D2|ENSG00000233802.7    174           FAM120A|ENSG00000048828.15      249
PTRF|ENSG00000177469.12--GOPC|ENSG00000047932.12           52     253       PTRF|ENSG00000177469.12       21            GOPC|ENSG00000047932.12         342
```




