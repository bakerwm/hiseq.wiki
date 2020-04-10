
# Design for ATACseq 

## Parameters

### required arguments

```
  -c CONFIG [CONFIG ...], --config CONFIG [CONFIG ...]
                        config, a tab-separated file; config for multiple
                        ATACseq samples in this format: [fq1 fq2 genome
                        outdir] support multiple config.txt files if
                        specified, ignore [--design], [--fq1, --fq2, -o,
                        --genome]
  -d DESIGN [DESIGN ...], --design DESIGN [DESIGN ...]
                        design, a json file, config for one ATACseq sample;
                        supprot multiple design.json files (ignore --fq1,
                        --fq2, --genome, --outdir)
  -1 FQ1 [FQ1 ...], --fq1 FQ1 [FQ1 ...]
                        read1 files, (or read1 of PE reads)
  -2 FQ2 [FQ2 ...], --fq2 FQ2 [FQ2 ...]
                        read2 of PE reads
  -o OUTDIR, --outdir OUTDIR
                        The directory to save results, default, current
                        working directory.
  -g {dm3,dm6,hg19,hg38,mm9,mm10}, --genome {dm3,dm6,hg19,hg38,mm9,mm10}
                        Reference genome : dm3, dm6, hg19, hg39, mm9, mm10,
                        default: hg19
  -n SMP_NAME, --smp_name SMP_NAME
                        Name of the experiment, works for only one input fastq
                        file
  --threads THREADS     Number of threads to launch, default [1]
  --overwrite           if spcified, overwrite exists file

```

### optional arguments

```
  --trimmed             specify if input files are trimmed
  --copy-raw-fq         whether copy the raw fastq files to output
  -m len_min, --len_min len_min
                        Minimum length of reads after trimming, defualt [15]
  -a adapter, --adapter3 adapter
                        3-Adapter, default: [CTGTCTCTTATACACATCT].
  --cut-before-trim cut1
                        cut bases before trimming adapter, Number of bases to
                        cut from each read, plus on 5-prime end, minus on
                        3-prime end, could be single, or double numbers, eg: 3
                        or -4 or 3,-4, default [0]
  --cut-after-trim cut2
                        cut bases after trimming adapter, Number of bases to
                        cut from each read, plus on 5-prime end, minus on
                        3-prime end, could be single, or double numbers, eg: 3
                        or -4 or 3,-4, default [0]
  -k {None,dm3,hg19,hg38,mm10}, --spikein {None,dm3,hg19,hg38,mm10}
                        Spike-in genome : dm3, hg19, hg38, mm10, default: None
  -x EXTRA_INDEX [EXTRA_INDEX ...], --extra-index EXTRA_INDEX [EXTRA_INDEX ...]
                        Provide alignment index(es) for alignment, support
                        multiple indexes. if specified, ignore -g, -k
  --extra-para EXTRA_PARA
                        Extra parameters for aligner, eg: -X 2000 for bowtie2.
                        default: [None]
  --genome-size GENOME_SIZE
                        The genome size for the genome. default: [0]; use
                        --genome
```

## Create `Config` file for samples

Here are two modes: `config.txt`, for mulitple samples; `config.json`, for one sample.

### `config.txt` - multiple samples

Expect for one genome analysis

```
#genome    sample_name    output_dir    fq1    fq2
```

### `config.json` - single sample

This is a `json` file for one sample, including more parameters (full version)

```
{
    "fq1": "/path-to-read1/1.fq.gz",
    "fq2": "/path-to-read2/2.fq.gz",
    "genome": "dm6",
    "outdir": "results"
}
```













