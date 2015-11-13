# Fusion Transcript Simulation Toolkit

## Generate fusions between coding exons of randomly selected pairs of genes

    FusionTranscriptSimulator RESOURCES/gencode.v19.annotation.gff3 Hg19.fa 100 > chims.fasta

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