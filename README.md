<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/nf-core-genephylomodeler_logo_dark.png">
    <img alt="nf-core/genephylomodeler" src="docs/images/nf-core-genephylomodeler_logo_light.png">
  </picture>
</h1>

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_In_GitHub_Codespaces-black?labelColor=grey&logo=github)](https://github.com/codespaces/new/nf-core/genephylomodeler)
[![GitHub Actions CI Status](https://github.com/nf-core/genephylomodeler/actions/workflows/nf-test.yml/badge.svg)](https://github.com/nf-core/genephylomodeler/actions/workflows/nf-test.yml)
[![GitHub Actions Linting Status](https://github.com/nf-core/genephylomodeler/actions/workflows/linting.yml/badge.svg)](https://github.com/nf-core/genephylomodeler/actions/workflows/linting.yml)[![AWS CI](https://img.shields.io/badge/CI%20tests-full%20size-FF9900?labelColor=000000&logo=Amazon%20AWS)](https://nf-co.re/genephylomodeler/results)[![Cite with Zenodo](http://img.shields.io/badge/DOI-10.5281/zenodo.XXXXXXX-1073c8?labelColor=000000)](https://doi.org/10.5281/zenodo.XXXXXXX)
[![nf-test](https://img.shields.io/badge/unit_tests-nf--test-337ab7.svg)](https://www.nf-test.com)

[![Nextflow](https://img.shields.io/badge/version-%E2%89%A525.10.4-green?style=flat&logo=nextflow&logoColor=white&color=%230DC09D&link=https%3A%2F%2Fnextflow.io)](https://www.nextflow.io/)
[![nf-core template version](https://img.shields.io/badge/nf--core_template-4.2.2-green?style=flat&logo=nfcore&logoColor=white&color=%2324B064&link=https%3A%2F%2Fnf-co.re)](https://github.com/nf-core/tools/releases/tag/4.2.2)
[![run with conda](http://img.shields.io/badge/run%20with-conda-3EB049?labelColor=000000&logo=anaconda)](https://docs.conda.io/en/latest/)
[![run with docker](https://img.shields.io/badge/run%20with-docker-0db7ed?labelColor=000000&logo=docker)](https://www.docker.com/)
[![run with singularity](https://img.shields.io/badge/run%20with-singularity-1d355c.svg?labelColor=000000)](https://sylabs.io/docs/)
[![Launch on Seqera Platform](https://img.shields.io/badge/Launch%20%F0%9F%9A%80-Seqera%20Platform-%234256e7)](https://cloud.seqera.io/launch?pipeline=https://github.com/nf-core/genephylomodeler)

[![Get help on Slack](http://img.shields.io/badge/slack-nf--core%20%23genephylomodeler-4A154B?labelColor=000000&logo=slack)](https://nfcore.slack.com/channels/genephylomodeler)[![Follow on Bluesky](https://img.shields.io/badge/bluesky-%40nf__core-1185fe?labelColor=000000&logo=bluesky)](https://bsky.app/profile/nf-co.re)[![Follow on Mastodon](https://img.shields.io/badge/mastodon-nf__core-6364ff?labelColor=FFFFFF&logo=mastodon)](https://mstdn.science/@nf_core)[![Watch on YouTube](http://img.shields.io/badge/youtube-nf--core-FF0000?labelColor=000000&logo=youtube)](https://www.youtube.com/c/nf-core)

## Introduction

**nf-core/genephylomodeler** is a bioinformatics pipeline that uses codon-based methods to detect natural selection given multiple sequence alignments of protein-coding genes. The pipeline fits evolutionary models and performs hypothesis testing using HyPhy, PAML, and other phylogenetic analysis tools. It takes a samplesheet with alignment files and phylogenetic trees as input, applies one or more tools of interest, and produces an output in JSON and text format.

<h1>
  <picture>
    <img alt="workflow-diagram" src="docs/images/genephylomodelerWorkflowDiagram.png">
  </picture>
</h1>

The pipeline currently supports tools from the following packages:

**HyPhy (Hypothesis Testing using Phylogenies)**

- Adaptive Branch-Site Random Effects Likelihood ([`aBSREL`](https://www.hyphy.org/methods/selection-methods/#absrel))
- Bayesian Graphical Model ([`BGM`](https://www.hyphy.org/methods/selection-methods/#bgm))
- Branch-Site Unrestricted Statistical Test for Episodic Diversification ([`BUSTED`](https://www.hyphy.org/methods/selection-methods/#busted))
- FUBAR Aproach to Directional Evolution ([`FADE`](https://www.hyphy.org/methods/selection-methods/#fade))
- Fixed Effects Likelihood ([`FEL`](https://www.hyphy.org/methods/selection-methods/#fel))
- Fast, Unconstrained Bayesian AppRoximation ([`FUBAR`](https://www.hyphy.org/methods/selection-methods/#fubar))
- Genetic Algorithm for Recombination Detection ([`GARD`](https://www.hyphy.org/methods/selection-methods/#gard))
- Mixed Effects Model of Evolution ([`MEME`](https://www.hyphy.org/methods/selection-methods/#meme))
- Test for Relaxation or Intensification of Selection ([`RELAX`](https://www.hyphy.org/methods/selection-methods/#relax))
- Single-Likelihood Ancestor Counting ([`SLAC`](https://www.hyphy.org/methods/selection-methods/#slac))

**PAML (Phylogenetic Analysis by Maximum Likelihood)**

- [`CODEML`](https://github.com/abacus-gene/paml/wiki/CODEML)

## Usage

> [!NOTE]
> If you are new to Nextflow and nf-core, please refer to [this page](https://nf-co.re/docs/get_started/environment_setup/overview) on how to set-up Nextflow. Make sure to [test your setup](https://nf-co.re/docs/get_started/run-your-first-pipeline) with `-profile test` before running the workflow on actual data.

First, prepare a samplesheet with your input data that looks as follows:

`samplesheet.csv`:

```csv
gene_name,alignment,tree,suite,tool,control_file
KSR2,/path/to/ksr2.fna,/path/to/ksr2.tree,hyphy,absrel,
KSR2,/path/to/ksr2.fna,/path/to/ksr2.tree,hyphy,busted,
Mx,/path/to/Mx.phy,/path/to/Mx.tree,paml,codeml,codeml.ctl
```

Each row represents a multiple sequence alignment for a gene.

Now, you can run the pipeline using:

```bash
nextflow run nf-core/genephylomodeler \
   -profile <docker/singularity/.../institute> \
   --input samplesheet.csv \
   --outdir <OUTDIR>
```

Note: Running the pipeline with `-profile docker` does not work on MacOS because HyPhy's Docker image is `linux/amd64`. Instead, use `-profile docker,arm64`.

> [!WARNING]
> Please provide pipeline parameters via the CLI or Nextflow `-params-file` option. Custom config files including those provided by the `-c` Nextflow option can be used to provide any configuration _**except for parameters**_; see [docs](https://nf-co.re/docs/running/run-pipelines#using-parameter-files).

For more details and further functionality, please refer to the [usage documentation](https://nf-co.re/genephylomodeler/usage) and the [parameter documentation](https://nf-co.re/genephylomodeler/parameters).

## Pipeline output

To see the results of an example test run with a full size dataset refer to the [results](https://nf-co.re/genephylomodeler/results) tab on the nf-core website pipeline page.
For more details about the output files and reports, please refer to the
[output documentation](https://nf-co.re/genephylomodeler/output).

## Credits

nf-core/genephylomodeler was originally written by Nina Xiong.

We thank the following people for their extensive assistance in the development of this pipeline:

- Areeba Rahu
- Nuha Kadak

## Contributions and Support

If you would like to contribute to this pipeline, please see the [contributing guidelines](docs/CONTRIBUTING.md).

For further information or help, don't hesitate to get in touch on the [Slack `#genephylomodeler` channel](https://nfcore.slack.com/channels/genephylomodeler) (you can join with [this invite](https://nf-co.re/join/slack)).

## Citations

This pipeline uses methods from [HyPhy](https://pubmed.ncbi.nlm.nih.gov/31504749/) and [PAML](https://pubmed.ncbi.nlm.nih.gov/9367129/).

The HyPhy test data uses an alignment of primate sequences for the KSR2 gene, a kinase suppressor of RAS-2, from [Enard et al, 2016](https://doi.org/10.7554/eLife.12469).

The CODEML test data uses alignment and tree files for the myxovirus gene sequences from ten mammal species and two birds from [Huo et al, 2007](https://pubmed.ncbi.nlm.nih.gov/17467195/).

An extensive list of references for the tools used by the pipeline can be found in the [`CITATIONS.md`](CITATIONS.md) file.

You can cite the `nf-core` publication as follows:

> **The nf-core framework for community-curated bioinformatics pipelines.**
>
> Philip Ewels, Alexander Peltzer, Sven Fillinger, Harshil Patel, Johannes Alneberg, Andreas Wilm, Maxime Ulysse Garcia, Paolo Di Tommaso & Sven Nahnsen.
>
> _Nat Biotechnol._ 2020 Feb 13. doi: [10.1038/s41587-020-0439-x](https://dx.doi.org/10.1038/s41587-020-0439-x).
