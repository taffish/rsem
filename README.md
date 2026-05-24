# taf-rsem

TAFFISH wrapper for [RSEM](https://deweylab.github.io/RSEM/), a package for
estimating gene and isoform expression levels from RNA-seq data. RSEM can
prepare transcript references, align reads through supported aligners, estimate
expression, simulate reads, generate BAM/Wiggle outputs, plot transcript/model
summaries, and run EBSeq helper workflows for differential expression.

This app packages upstream RSEM `v1.3.3` from the official GitHub release
tarball. The upstream source still prints `Current version: RSEM v1.3.1` from
`rsem-calculate-expression --version`; this is an upstream banner string in the
`v1.3.3` source tree, not a TAFFISH package version mismatch.

Package metadata:

```text
name: rsem
command: taf-rsem
version: 1.3.3-r2
kind: tool
image: ghcr.io/taffish/rsem:1.3.3-r2
upstream release: v1.3.3
upstream runtime version: Current version: RSEM v1.3.1
native platforms: linux/amd64, linux/arm64
```

## Install

After the TAFFISH Hub index has been updated:

```sh
taf update
taf install rsem
```

Install the exact release:

```sh
taf install rsem 1.3.3-r2
```

For local testing before the app is published to the public index:

```sh
taf install --from .
```

## Usage

Show TAFFISH wrapper help and package version:

```sh
taf-rsem --help
taf-rsem --version
```

Show upstream RSEM help and runtime version:

```sh
taf-rsem -- --help
taf-rsem -- --version
taf-rsem rsem-calculate-expression --version
```

The default upstream command is `rsem-calculate-expression`. Since TAFFISH
command mode treats a non-option first argument as an executable inside the
container, use `--` when the first RSEM argument is a FASTQ/SAM/BAM path:

```sh
taf-rsem --bowtie2 --no-bam-output -p 8 reads.fq ref/sample sample
taf-rsem -- reads.fq ref/sample sample
taf-rsem rsem-calculate-expression --bowtie2 reads.fq ref/sample sample
```

Prepare a transcript reference and Bowtie2 index:

```sh
taf-rsem rsem-prepare-reference --bowtie2 transcripts.fa ref/sample
```

Estimate expression from paired-end reads:

```sh
taf-rsem --bowtie2 --paired-end -p 8 reads_1.fq.gz reads_2.fq.gz ref/sample sample
```

Estimate expression from an existing transcriptome-aligned BAM:

```sh
taf-rsem --alignments -p 4 sample.transcript.bam ref/sample sample
```

Generate an expression count matrix and run EBSeq helpers:

```sh
taf-rsem rsem-generate-data-matrix s1.genes.results s2.genes.results > genes.matrix
taf-rsem rsem-run-ebseq genes.matrix 1,1 genes.ebseq.results
taf-rsem rsem-control-fdr genes.ebseq.results 0.05 genes.de.txt
```

## Runtime Contents

The image builds RSEM from the official `v1.3.3` source tarball and verifies the
tarball SHA256 during the image build. It installs RSEM into `/usr/local/bin`
using upstream `make install`, including the compiled RSEM helpers and the
bundled modified `samtools-1.3/samtools`.

Packaged RSEM user-facing commands include:

- `rsem-calculate-expression`
- `rsem-prepare-reference`
- `rsem-simulate-reads`
- `rsem-generate-data-matrix`
- `rsem-plot-model`
- `rsem-plot-transcript-wiggles`
- `rsem-gen-transcript-plots`
- `rsem-refseq-extract-primary-assembly`
- `rsem-gff3-to-gtf`
- `extract-transcript-to-gene-map-from-trinity`
- `convert-sam-for-rsem`
- `rsem-run-ebseq`
- `rsem-control-fdr`
- `rsem-generate-ngvector`

Runtime dependencies installed in the container include Perl, `perl-doc`
/ `perldoc` for upstream POD help, Python 3, R/Rscript, Debian `r-bioc-ebseq`,
Bowtie, Bowtie2, HISAT2, STAR, Debian samtools, gzip, bzip2, xz, and common
shared libraries. RSEM's own bundled
`samtools-1.3/samtools` is also installed because upstream scripts refer to it
for several RSEM-specific BAM operations.

## Boundaries

Core RSEM workflows, aligner-backed reference preparation, expression
estimation, simulation, plotting scripts, GFF3/RefSeq helpers, and EBSeq helper
entry points are packaged for offline container use.

pRSEM is not enabled in this core app. Upstream pRSEM pulls in an old,
specialized ChIP-seq prior workflow with UCSC `bigWigSummary` downloads,
SPP/IDR tooling, old R/Bioconductor assumptions, and extra ChIP-seq processing
dependencies. The pRSEM options visible in upstream help are therefore a
documented boundary for this app rather than a smoke-tested feature surface.

STAR index generation can be memory intensive on real genomes. The image
contains STAR, but smoke tests use a small Bowtie2 transcriptome path rather
than building large genome indices.

## Platform

This app is declared native `linux/amd64` and `linux/arm64`. RSEM is built from
source and the runtime dependencies are Debian packages available for both
architectures. No Docker/Podman platform emulation is embedded in the wrapper.

## Licensing

RSEM is distributed under GPLv3. The TAFFISH app repository `LICENSE` is Apache-2.0. The upstream
`COPYING` file remains included in the image at `/opt/rsem/doc/COPYING`.
The runtime also includes Debian-packaged third-party tools and R packages with
their own license terms, including Bowtie, Bowtie2, HISAT2, STAR, samtools, R,
and EBSeq.

## Smoke Coverage

Smoke tests are self-contained and run without network access. They check:

- Package version marker `1.3.3` and upstream runtime banner
  `Current version: RSEM v1.3.1`.
- Main RSEM help surfaces and EBSeq wrapper help.
- Bowtie, Bowtie2, HISAT2, STAR, Debian samtools, bundled samtools 1.3, Perl,
  perldoc, Python 3, Rscript, and EBSeq availability.
- Reference preparation with Bowtie2 on a tiny transcript FASTA.
- A tiny Bowtie2-backed `rsem-calculate-expression` run that writes
  `sample.isoforms.results` and `sample.genes.results`.
- `rsem-generate-data-matrix` on minimal synthetic result files.

The smoke tests verify container integrity and representative basic behavior;
they do not replace full RNA-seq scientific validation on real data.

## License Boundary

The TAFFISH app packaging files are licensed under Apache-2.0. The packaged upstream RSEM software is covered by: GPL-3.0-only with bundled third-party components. Bundled third-party components, datasets, models, and external resources keep their own license terms.

## Upstream

- Source: <https://github.com/deweylab/RSEM>
- Home/manual: <https://deweylab.github.io/RSEM/>
- Release: <https://github.com/deweylab/RSEM/releases/tag/v1.3.3>
- Source tarball: <https://github.com/deweylab/RSEM/archive/refs/tags/v1.3.3.tar.gz>
- Source tarball SHA256:
  `90e784dd9df8346caa2a7e3ad2ad07649608a51df1c69bfb6e16f45e611a40dc`

Recommended citation for RSEM is Li and Dewey 2011, DOI
`10.1186/1471-2105-12-323`, PMID `21816040`. EBSeq helper usage should also
cite Leng et al. 2013, DOI `10.1093/bioinformatics/btt087`, PMID `23428641`.
