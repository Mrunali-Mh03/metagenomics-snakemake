# metagenomics-snakemake

A Snakemake workflow for shotgun metagenomic profiling of gut microbiome samples:
quality control, host read removal, taxonomic classification, and abundance estimation.

Built as a reproducible reimplementation of a pipeline previously run by hand for
[Metagenomics-NGS-ML](https://github.com/Mrunali-Mh03/Metagenomics-NGS-ML).
The output matrix is column-for-column identical to the one that analysis consumed.

---

## Pipeline

```
raw reads ──┬── fastqc_raw ──────────────────┐
            │                                │
            └── fastp ── host_removal ── kraken2 ── bracken ── merge_bracken
                 │            ▲                                      │
                 │            │                                      ▼
                 │      bowtie2_index                    combined_abundance.tsv
                 │
                 └──────────────────────── multiqc
```

Eight rules. Every tool runs in its own conda environment, created and pinned by
Snakemake rather than installed by hand.

| Rule | Tool | Purpose |
| --- | --- | --- |
| `fastqc_raw` | FastQC 0.12.1 | Quality metrics on raw reads |
| `fastp` | fastp 0.26.0 | Adapter and quality trimming |
| `bowtie2_index` | Bowtie2 2.5.4 | Build host reference index (runs once) |
| `bowtie2_host_removal` | Bowtie2 2.5.4 | Discard reads aligning to the host |
| `kraken2` | Kraken2 2.1.3 | Taxonomic classification |
| `bracken` | Bracken 3.0 | Species-level abundance re-estimation |
| `merge_bracken` | Bracken 3.0 | Combine per-sample tables into one matrix |
| `multiqc` | MultiQC 1.25 | Aggregate QC report |

---

## Quick start

```bash
mamba create -n smk -c conda-forge -c bioconda snakemake pandas
conda activate smk

snakemake --dry-run --cores 1          # inspect the DAG
snakemake --cores 4 --use-conda        # run
```

Adding a sample means adding a row to `config/samples.tsv`. No code changes.

---

## Configuration

`config/config.yaml`:

| Key | Meaning |
| --- | --- |
| `samples` | Path to the sample sheet |
| `reads_dir` | Directory holding the input FASTQ files |
| `kraken2_db` | Path to the Kraken2 database directory |
| `read_length` | Read length for Bracken's distribution file (50/75/100/150/200/250/300) |
| `kraken2_db_version` | Recorded for provenance — different databases give different calls |
| `threads` | Default thread count |

---

## Test configuration and its limits

The bundled test case is deliberately small so the workflow can be run end to end
in minutes. **Three things about it are not production settings**, and the results
below should be read with that in mind.

**Reads.** Two samples from SRA study `SRP570890` (`SRR32732804`, Adenoma;
`SRR32732807`, Control), truncated to the first 25,000 spots:

```bash
fastq-dump -X 25000 --split-files --gzip -O resources/reads SRR32732804 SRR32732807
```

This submission is single-end, 151 bp. The workflow is written for single-end input.

**Host reference: chromosome 21 only.** The full GRCh38 Bowtie2 index is ~4 GB.
The test uses chr21 (46 Mb) instead, which means host removal **aligned 0.00% of
reads** in both samples. That is the expected result — chr21 is ~1.5% of the genome
and stool metagenomes carry only a small human fraction to begin with — but it means
the rule is validated structurally, not biologically. For real use, point
`bowtie2_index` at a full host genome.

**Kraken2 database: Standard-8 (capped at 8 GB, build 2026-10-22).** The cap drops
minimizers, which raises the unclassified fraction:

| Sample | Unclassified | Species called |
| --- | --- | --- |
| SRR32732804 | 54.66% | 54 |
| SRR32732807 | 40.42% | 45 |

The full Standard database typically leaves 20–40% unclassified on gut metagenomes.
Swap it in via `kraken2_db` in the config.

---

## Test results

Despite the reduced settings, the classifications are biologically coherent.
Both samples are *Bacteroidota*-dominated, as expected for human stool, and the
dominant species differ between individuals:

| | SRR32732804 | SRR32732807 |
| --- | --- | --- |
| Top species | *B. xylanisolvens* (23.1%) | *B. ovatus* (14.4%) |
| Second | *B. zhangwenhongii* (4.3%) | *B. uniformis* (13.3%) |
| Third | *B. thetaiotaomicron* (0.5%) | *B. fragilis* (3.8%) |

76 species across the union of both samples, 23 of them shared. The zeros in the
combined matrix are real — two people carrying different species of the same genus —
not a processing failure.

`results/bracken/combined_abundance.tsv` carries `name`, `taxonomy_id`,
`taxonomy_lvl`, then `{sample}_num` and `{sample}_frac` per sample.

---

## Scaling up

Three changes, all in config or resources:

1. Replace `resources/host/chr21.fa` with a full host genome
2. Point `kraken2_db` at the full Standard database
3. Drop `--memory-mapping` from the `kraken2` rule if the database fits in RAM
   (it is there so an 8 GB database runs on a 16 GB laptop)

Nothing in `workflow/Snakefile` changes.

---

## Repository structure

```text
├── config/
│   ├── config.yaml              # paths, database version, read length
│   └── samples.tsv              # sample sheet (tab-separated)
├── workflow/
│   ├── Snakefile                # all eight rules
│   └── envs/
│       ├── qc.yaml              # FastQC
│       ├── trim.yaml            # fastp
│       ├── align.yaml           # Bowtie2, samtools
│       ├── classify.yaml        # Kraken2, Bracken
│       └── multiqc.yaml         # MultiQC
└── .gitignore                   # excludes results, databases, reads
```

Reference databases, raw reads and generated results are not tracked. Only the
workflow definition is.

---

## Notes

- Snakemake 9.27.2, tested on WSL2 (Ubuntu) with 16 GB RAM
- `--memory-mapping` is enabled on the Kraken2 rule so the 8 GB database runs
  without loading into memory; remove it if you have the RAM
- Raw reads come from SRA study `SRP570890`, which is public. Clinical metadata for
  that study is **not** in the SRA record

## License

MIT License, 2026, Mrunali Jitendra Mhatre.
