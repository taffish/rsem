FROM debian:12-slim AS builder

ARG RSEM_VERSION=1.3.3
ARG RSEM_TAG=v1.3.3
ARG RSEM_SHA256=90e784dd9df8346caa2a7e3ad2ad07649608a51df1c69bfb6e16f45e611a40dc
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            curl \
            build-essential \
            perl \
            perl-doc \
            zlib1g-dev \
            libbz2-dev \
            liblzma-dev \
            libcurl4-openssl-dev \
            tar \
            gzip; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /opt

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/deweylab/RSEM/archive/refs/tags/${RSEM_TAG}.tar.gz" \
      -o rsem.tar.gz; \
    echo "${RSEM_SHA256}  rsem.tar.gz" | sha256sum -c -; \
    mkdir -p /opt/rsem-source; \
    tar -xzf rsem.tar.gz -C /opt/rsem-source --strip-components=1; \
    rm rsem.tar.gz

WORKDIR /opt/rsem-source

RUN set -eux; \
    make -j"$(nproc)"; \
    make -C EBSeq rsem-for-ebseq-calculate-clustering-info; \
    make install prefix=/usr/local; \
    install -p -m 755 rsem-run-ebseq rsem-control-fdr rsem-generate-ngvector /usr/local/bin/; \
    install -d /usr/local/bin/EBSeq; \
    install -p -m 755 EBSeq/rsem-for-ebseq-find-DE /usr/local/bin/EBSeq/; \
    install -p -m 755 EBSeq/rsem-for-ebseq-generate-ngvector-from-clustering-info /usr/local/bin/EBSeq/; \
    install -p -m 755 EBSeq/rsem-for-ebseq-calculate-clustering-info /usr/local/bin/EBSeq/; \
    install -d /opt/rsem/doc; \
    install -p -m 644 README.md COPYING /opt/rsem/doc/; \
    printf '%s\n' "${RSEM_VERSION}" > /opt/rsem/VERSION.txt; \
    rsem-calculate-expression --version 2>&1 | grep -Fx "Current version: RSEM v1.3.1" >/dev/null; \
    rsem-prepare-reference --help 2>&1 | grep -F "rsem-prepare-reference" >/dev/null; \
    rsem-run-ebseq --help 2>&1 | grep -F "rsem-run-ebseq" >/dev/null; \
    /usr/local/bin/samtools-1.3/samtools --version 2>&1 | grep -F "samtools 1.3" >/dev/null

FROM debian:12-slim

ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            perl \
            perl-doc \
            python3 \
            python-is-python3 \
            r-base-core \
            r-bioc-ebseq \
            bowtie \
            bowtie2 \
            hisat2 \
            rna-star \
            samtools \
            libstdc++6 \
            zlib1g \
            libbz2-1.0 \
            liblzma5 \
            libcurl4 \
            gzip \
            bzip2 \
            xz-utils \
            procps; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /usr/local/bin /usr/local/bin
COPY --from=builder /opt/rsem /opt/rsem

RUN set -eux; \
    test "$(cat /opt/rsem/VERSION.txt)" = "1.3.3"; \
    rsem-calculate-expression --version 2>&1 | grep -Fx "Current version: RSEM v1.3.1" >/dev/null; \
    rsem-calculate-expression --help 2>&1 | grep -F "rsem-calculate-expression" >/dev/null; \
    rsem-prepare-reference --help 2>&1 | grep -F "rsem-prepare-reference" >/dev/null; \
    rsem-run-ebseq --help 2>&1 | grep -F "rsem-run-ebseq" >/dev/null; \
    /usr/local/bin/samtools-1.3/samtools --version 2>&1 | grep -F "samtools 1.3" >/dev/null; \
    bowtie --version 2>&1 | grep -F "version 1." >/dev/null; \
    bowtie2 --version 2>&1 | grep -F "version 2." >/dev/null; \
    hisat2 --version 2>&1 | grep -F "version 2." >/dev/null; \
    STAR --version >/dev/null; \
    samtools --version >/dev/null; \
    Rscript -e 'library(EBSeq); cat(as.character(packageVersion("EBSeq")), "\n")' >/dev/null; \
    python3 --version >/dev/null; \
    perl -v >/dev/null

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=rsem
