taf-rsem 1.3.3-r2

RSEM estimates gene and isoform expression from RNA-seq data. This app packages
upstream RSEM v1.3.3, although the upstream --version banner still reports
"Current version: RSEM v1.3.1" from the v1.3.3 source tree.

Usage:
  taf-rsem [-h | --help]
  taf-rsem [-v | --version]
  taf-rsem [RSEM_CALCULATE_EXPRESSION_OPTIONS...]
  taf-rsem -- [RSEM_CALCULATE_EXPRESSION_ARGS...]
  taf-rsem COMMAND [ARGS...]
  taf-rsem --compile [ARGS...]

Wrapper options:
  -h, --help       Show this TAFFISH app help
  -v, --version    Show TAFFISH package version
  --compile        Print generated shell code instead of running it
  --               Stop wrapper option parsing and pass following args to
                   rsem-calculate-expression

Default upstream command:
  taf-rsem -- --help
  taf-rsem -- --version
  taf-rsem --bowtie2 --no-bam-output -p 8 reads.fq ref/sample sample
  taf-rsem -- reads.fq ref/sample sample

Command mode:
  taf-rsem rsem-calculate-expression --version
  taf-rsem rsem-prepare-reference --bowtie2 transcripts.fa ref/sample
  taf-rsem rsem-simulate-reads ref/sample theta.model 0.1 100 50 sim
  taf-rsem rsem-generate-data-matrix s1.genes.results s2.genes.results
  taf-rsem rsem-run-ebseq genes.matrix 1,1 genes.ebseq.results
  taf-rsem rsem-control-fdr genes.ebseq.results 0.05 genes.de.txt

Important wrapper detail:
  RSEM's default command accepts positional inputs near the end of the command
  line. If the first argument is a read file, reference name, SAM/BAM/CRAM file,
  or another non-option token, use either "taf-rsem -- ..." or explicit command
  mode "taf-rsem rsem-calculate-expression ...". Option-leading calls such as
  "taf-rsem --bowtie2 reads.fq ref sample" are passed to the default command.

Common workflows:
  Prepare Bowtie2 transcript references:
    taf-rsem rsem-prepare-reference --bowtie2 transcripts.fa ref/sample

  Estimate single-end expression with Bowtie2:
    taf-rsem --bowtie2 --no-bam-output -p 8 reads.fq ref/sample sample

  Estimate paired-end expression:
    taf-rsem --bowtie2 --paired-end -p 8 reads_1.fq.gz reads_2.fq.gz ref/sample sample

  Use existing transcriptome alignments:
    taf-rsem --alignments -p 4 sample.transcript.bam ref/sample sample

Common RSEM options:
  -p INT               Threads for aligner, estimation, and samtools sort
  --bowtie             Use Bowtie 1
  --bowtie2            Use Bowtie 2
  --star               Use STAR
  --hisat2-hca         Use HISAT2 with Human Cell Atlas SMART-Seq2 parameters
  --paired-end         Input reads are paired-end
  --alignments         Input is SAM/BAM/CRAM instead of FASTQ/FASTA reads
  --no-bam-output      Do not keep transcript/genome BAM outputs
  --append-names       Append gene/transcript names to output IDs when present
  --estimate-rspd      Estimate the read start position distribution
  --calc-ci            Calculate credibility intervals

Packaged commands:
  rsem-calculate-expression, rsem-prepare-reference, rsem-simulate-reads,
  rsem-generate-data-matrix, rsem-plot-model, rsem-plot-transcript-wiggles,
  rsem-gen-transcript-plots, rsem-gff3-to-gtf,
  rsem-refseq-extract-primary-assembly, extract-transcript-to-gene-map-from-trinity,
  convert-sam-for-rsem, rsem-run-ebseq, rsem-control-fdr, rsem-generate-ngvector.

Packaged runtime tools:
  Perl, perldoc, Python 3, R/Rscript, EBSeq, Bowtie, Bowtie2, HISAT2, STAR,
  Debian samtools, and RSEM's bundled modified samtools 1.3.

Outputs:
  Typical expression runs write sample.isoforms.results, sample.genes.results,
  sample.stat/, and optional BAM, Wiggle, model plot, posterior mean, and
  credibility interval files depending on options.

Platform:
  Native platforms are linux/amd64 and linux/arm64. The app is built from source
  and does not embed Docker/Podman --platform emulation options.

License:
  TAFFISH app packaging: Apache-2.0.
  Upstream software: GPL-3.0-only with bundled third-party components.
  Bundled components, data, models, and external resources keep their
  own license terms.

Boundaries:
  pRSEM is not enabled in this core app. Upstream pRSEM depends on an old
  ChIP-seq prior workflow with UCSC bigWigSummary downloads, SPP/IDR tooling,
  and extra R/Bioconductor dependencies. STAR is included, but large genome STAR
  index builds can require substantial memory and are not part of smoke tests.
