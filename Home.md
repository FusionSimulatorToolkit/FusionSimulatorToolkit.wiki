# Fusion Transcript Simulation Toolkit

## Generate fusions between coding exons of randomly selected pairs of genes

    FusionTranscriptSimulator RESOURCES/gencode.v19.annotation.gff3 Hg19.fa 100 > chims.fasta

An example fusion transcript:


```
>APOM|ENSG00000204444.6--SLC16A5|ENSG00000170190.11 APOM|ENST00000375918.2--SLC16A5|ENST00000578376.1 chr6:31620193-31620328,31624249-31624403,31625002-31625075,31625157-31625255[+] chr17:73089684-73089930,73094133-73094276,73096102-73096911,73100065-73100275[+] FusedAt:464
CCCCAAACCTGCCACCGACGGCCACTTCCGTTTCCCCGATAGTATTTGGGGATCTCGAAGCGATACTTCCGGCTCCCCCCAGGTCCCCAAGCTTTACTTTTGTGGGGCACGACGAGAAAGTCCGCAGCCCCAAACATTCCCAGAGGTCCACTTGGGCCAGTGGTACTTTATCGCAGGGGCAGCTCCCACCAAGGAGGAGTTGGCAACTTTTGACCCTGTGGACAACATTGTCTTCAATATGGCTGCTGGCTCTGCCCCGATGCAGCTCCACCTTCGTGCTACCATCCGCATGAAAGATGGGCTCTGTGTGCCCCGGAAATGGATCTACCACCTGACTGAAGGGAGCACAGATCTCAGAACTGAAGGCCGCCCTGACATGAAGACTGAGCTCTTTTCCAGCTCATGCCCAGGTGGAATCATGCTGAATGAGACAGGCCAGGGTTACCAGCGCTTTCTCCTCTACAgcagcagccacattggcagtgaggccgtggcagcgtcggcagcagaggatgccccaggccctggagcgtgcagatggcagctgggcctgggtggtgctgctggccaccatggtgacccagggcctcaccctgggcttccccacgtgtatcggcatcttcttcactgaattgcaatgggagttccaggccagcaacagcgagacctcttggttcccctccatcctcacggctgtgctccacatggcagggcccctgtgcagcatcctggtgggacgcttcggctgccgagtgaccgtgatgctggggggcgtgctggccagcctgggcatggtggccagctccttctctcacaacctcagccagctctacttcacagcaggattcatcacaggcctgggcatgtgcttcagcttccagtcaagcatcacggtgctgggcttctactttgtccgccggcgggtgctggccaacgcgctggcctcgatgggcgtctccctgggcatcaccctctggccgctgctctcccgctaccttctggagaacctgggctggaggggtaccttccttgtcttcggcgggatctttctccactgctgcatctgcggggccatcataaggcctgtggccaccagtgtggcccctgagaccaaagaatgtcccccgccacctcccgagacacctgcacttggctgcctggctgcatgcggccggaccatccagcgccacctggccttcgacatcctgcggcacaacacaggctactgcgtgtacatactgggtgtgatgtggtccgtcctgggcttcccactgccacaagtcttcctggtgccatatgccatgtggcacagcgtggacgagcagcaggcagccctcctcatctccatcatcggcttcagcaacatcttcctgaggcccctagccgggctgatggcaggacggccggcctttgctagccaccgcaagtacctgttcagcctggcactcctgctcaatgggctcactaacctggtgtgtgcggcatcaggtgacttctgggtgctcgtgggctactgcctggcgtacagcgtgtccatgagtggcatcggcgccctcatcttccaggttctcatggacatcgtccccatggatcagttccccagagccctgggactcttcactgtcctggacggccttgctttcctcatctccccaccactggccgggttgctcctggacgccaccaacaactttagctatgttttctacatgtccagcttcttcctcatctcagctgccctcttcatgggtggcagcttctacgccctgcagaagaaggagcaaggcaagcaggctgtcgcggcggatgccctggagcgggatcttttcttggaagccaaagacggtcctgggaagcaacggtcccctgagatcat
```


## Combine fusion transcripts with reference cDNAs

    cat chims.fa ref_trans.cdna > combined.transcripts.fasta

## Quantify transcripts based on a genuine RNA-Seq data set

       $TRINITY_HOME/util/align_and_estimate_abundance.pl \
                    --transcripts combined.transcripts.fasta \
                    --est_method RSEM \
                    --aln_method bowtie \
                    --prep_reference \
                    --seqType fq \
                    --left adipose-ERR030880_1.fastq.gz.revised.gz \
                    --right adipose-ERR030880_2.fastq.gz.revised.gz \
                    --output_dir RSEM_outdir


## Simulate a broad range of expression levels for the fusion transcripts

      simulate_fusion_trans_expr_vals.pl \
           RSEM_outdir/RSEM.isoforms.results \
           combined_transcripts.fasta \
        > target.forSimulation.RSEM.isoforms.results

## Simulate RNA-Seq reads using RSEM

         rsem-simulate-reads combined.transcripts.fasta.RSEM \
                              RSEM_outdir/RSEM.stat/RSEM.model \
                              target.forSimulation.RSEM.isoforms.results\
                              0.01  30000000  sim_reads


And that's it.  Now you have simulated fusion transcript and simulated RNA-Seq reads.