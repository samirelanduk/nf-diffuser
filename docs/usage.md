# samirelanduk/nf-diffuser: Usage

> _Documentation of pipeline parameters is generated automatically from the pipeline schema and can no longer be found in markdown files._

## Introduction

samirelanduk/nf-diffuser generates images from text prompts using latent diffusion. Each row of the input samplesheet describes one image: the prompt to steer generation towards, optionally a prompt to steer it away from, and the settings used to generate it. Stable Diffusion 1.5 is used by default, but any compatible model checkpoint can be provided.

## Samplesheet input

You will need to create a samplesheet with information about the images you would like to generate before running the pipeline. Use this parameter to specify its location. It has to be a comma-separated file with up to 9 columns, and a header row as shown in the examples below.

```bash
--input '[path to samplesheet file]'
```

### Minimal samplesheet

Only the `sample` and `prompt` columns are required. Every other setting falls back to its default:

```csv title="samplesheet.csv"
sample,prompt
TREE,"A photo of a tree"
SKY,"A beautiful panorama of the sky"
```

### Full samplesheet

All columns can be set per row. Optional columns can be left empty for individual rows, or left out of the samplesheet altogether:

```csv title="samplesheet.csv"
sample,prompt,negative_prompt,width,height,steps,cfg,sampler,schedule
TREE,"A photo of a tree","animals, people, text",768,512,30,5,heun,exponential
SKY,"A beautiful panorama of the sky",,,,,,,
```

| Column            | Required | Default  | Description                                                                                                                                |
| ----------------- | -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `sample`          | Yes      |          | Custom name identifying the image to be generated. Used to name output files. Must not contain spaces - the pipeline will exit if it does. |
| `prompt`          | Yes      |          | The prompt describing what the generated image should contain.                                                                             |
| `negative_prompt` | No       | (empty)  | The prompt describing what the generated image should avoid.                                                                               |
| `width`           | No       | `512`    | Width of the generated image in pixels. Must be a whole number.                                                                            |
| `height`          | No       | `512`    | Height of the generated image in pixels. Must be a whole number.                                                                           |
| `steps`           | No       | `20`     | Number of denoising steps. More steps are slower but can give more detailed images. Must be a whole number.                                |
| `cfg`             | No       | `7.5`    | Classifier-free guidance scale: how strongly generation is steered towards the prompt and away from the negative prompt. Must be ≥ 1.      |
| `sampler`         | No       | `euler`  | Sampling algorithm used to denoise the image: `euler` or `heun`. `heun` is more accurate but takes roughly twice as long per step.         |
| `schedule`        | No       | `karras` | Noise schedule: `karras` or `exponential`.                                                                                                 |

Prompts frequently contain commas, so wrap them in double quotes as in the examples above.

An [example samplesheet](../assets/samplesheet.csv) has been provided with the pipeline.

## Single prompt input

To generate a single image without creating a samplesheet, provide the prompt directly with `--prompt` instead of `--input`:

```bash
--prompt "A photo of a tree"
```

This is equivalent to a samplesheet with one row whose `sample` is `prompt` and whose optional columns are left empty, so all settings use their defaults and output files are prefixed with `prompt`. The `--input` and `--prompt` parameters are mutually exclusive: exactly one must be provided.

## Model

The pipeline needs a Stable Diffusion 1.5 checkpoint in [safetensors](https://huggingface.co/docs/safetensors) format, containing the CLIP text encoder, UNet and VAE weights in a single file. The same model is used for every sample in the run.

By default, the pipeline downloads [Stable Diffusion 1.5](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5) itself, so no model needs to be specified. To use a different model, either give its name from the pipeline's [Hugging Face model catalogue](#hugging-face-models):

```bash
--model_name DreamShaper8
```

Alternatively, specify the location of any checkpoint file, either a local path or a URL:

```bash
--model '[path to model.safetensors]'
```

`--model` always takes precedence over `--model_name`, including the default.

### Hugging Face models

In the same way that nf-core pipelines use [iGenomes](https://nf-co.re/docs/usage/reference_genomes) so that a reference genome can be selected with `--genome GRCh38`, this pipeline has a config file that maps model names to checkpoint files on the [Hugging Face Hub](https://huggingface.co/). Use `--model_name` with one of the keys below, and the checkpoint will be downloaded automatically. Every entry is pinned to a specific commit of its repository, so a given `--model_name` always resolves to exactly the same weights.

| Key                     | Hugging Face repository                                                                                           | Size   |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------- | ------ |
| `SD1.5`                 | [stable-diffusion-v1-5/stable-diffusion-v1-5](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5) | 4.3 GB |
| `DreamShaper8`          | [Lykon/DreamShaper](https://huggingface.co/Lykon/DreamShaper)                                                     | 2.1 GB |
| `CyberRealistic9`       | [cyberdelia/CyberRealistic](https://huggingface.co/cyberdelia/CyberRealistic)                                     | 2.1 GB |
| `Openjourney`           | [prompthero/openjourney](https://huggingface.co/prompthero/openjourney)                                           | 2.1 GB |
| `DreamlikeDiffusion1.0` | [dreamlike-art/dreamlike-diffusion-1.0](https://huggingface.co/dreamlike-art/dreamlike-diffusion-1.0)             | 2.1 GB |

To see the exact files used, look at [`conf/hf.config`](../conf/hf.config). Each model is released under its own licence, so check the model card linked above before using the outputs.

Checkpoints are large (2 to 4 GB) and are downloaded into the Nextflow work directory at the start of each run. `-resume` will reuse a previous download, but if you run the pipeline often it is faster to download the file once and pass it with `--model`.

#### Using a mirror

Files are downloaded from `https://huggingface.co` by default. If you have access to a mirror of the Hugging Face Hub, point the pipeline at it with `--hf_base`:

```bash
--hf_base 'https://hf-mirror.example.org'
```

#### Adding your own models

As with iGenomes, the catalogue is just a `params.models` map, so you can supply your own in a custom config file and pass it with `-c`:

```groovy title="my_models.config"
params {
    models {
        'MyModel' {
            model = 'https://huggingface.co/<owner>/<repo>/resolve/<commit>/<file>.safetensors'
        }
    }
}
```

```bash
nextflow run samirelanduk/nf-diffuser -c my_models.config --model_name MyModel ...
```

If the built-in catalogue conflicts with your own config, it can be disabled entirely with `--hf_ignore`.

## Image QC

Every generated image is assessed, and the results are shown in the Image QC section of the MultiQC report: a thumbnail gallery of every image with its prompt and settings, and a violin plot of each set of metrics across images. Every metric also appears as a column in the General Statistics table.

By default, the pipeline calculates:

| Metric               | Description                                                                                                                                                                                                                            |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Brightness           | Mean luminance (0 to 255).                                                                                                                                                                                                             |
| Contrast             | Standard deviation of luminance. Near zero means a blank image.                                                                                                                                                                        |
| Clipping             | Percentage of pixels that are pure black or pure white.                                                                                                                                                                                |
| Sharpness            | Variance of the Laplacian. Low values mean a blurry image, but smooth subjects such as sky also score low.                                                                                                                             |
| Noise                | Standard deviation of Gaussian noise, estimated with Immerkær's method. High values suggest too few steps.                                                                                                                             |
| Colourfulness        | Hasler and Süsstrunk colourfulness. Below ~15 is close to greyscale.                                                                                                                                                                   |
| Entropy              | Shannon entropy of the luminance histogram, in bits.                                                                                                                                                                                   |
| CLIPScore            | [CLIPScore](https://doi.org/10.18653/v1/2021.emnlp-main.595) between the image and its prompt: 100 × the cosine similarity of their [CLIP ViT-L/14](https://huggingface.co/openai/clip-vit-large-patch14) embeddings, floored at zero. |
| CLIPScore (negative) | The same score between the image and its negative prompt, if it has one. Lower is better.                                                                                                                                              |

CLIPScore needs the CLIP ViT-L/14 model (1.7 GB), which is downloaded from Hugging Face at a fixed revision. Skip it with `--skip_clipscore`, or skip all image QC with `--skip_qc`.

With `--run_pickscore`, images are also scored with [PickScore](https://huggingface.co/yuvalkirstain/PickScore_v1), a CLIP model fine-tuned on human preferences between generated images, which rates both prompt adherence and appeal. It is calculated for the prompt and negative prompt in the same way as CLIPScore. The model is 3.9 GB.

All metrics run on CPU. CLIPScore and PickScore take a few seconds per image.

Cells in the General Statistics table are highlighted when an image looks broken: red when contrast is below 2 (a blank image, e.g. from a NaN latent or a safety checker), and orange when over 25% of pixels are clipped to pure black or white.

### QC models

To use a local copy of the CLIPScore or PickScore model, e.g. when running offline, download every file in the Hugging Face repository listed in [`conf/hf.config`](../conf/hf.config) into a directory and pass it with `--clipscore_model` or `--pickscore_model`. Any Hugging Face transformers CLIP model can be used in the same way, e.g. a smaller ViT-B/32 for faster CLIPScore:

```bash
--clipscore_model '[path to directory]'
```

### Customising the report

How the metrics are presented is defined in the pipeline's MultiQC config, [`assets/multiqc_config.yml`](../assets/multiqc_config.yml): the title, description, colour scale and order of each metric, and the thresholds for highlighting cells. To change them, copy that file, edit it, and pass it with `--multiqc_config`. For example, to also highlight blurry images:

```yaml
sharpness:
  title: "Sharpness"
  cond_formatting_rules:
    warn: [{ lt: 50 }]
  cond_formatting_colours:
    - warn: "#f0ad4e"
```

The size of the gallery thumbnails, 256 pixels by default, can be changed with the `IMAGEQC_GALLERY` module's arguments in a custom config passed with `-c`:

```groovy title="gallery.config"
process {
    withName: 'IMAGEQC_GALLERY' {
        ext.args = '--thumbnail-size 128'
    }
}
```

## Running the pipeline

The typical command for running the pipeline is as follows:

```bash
nextflow run samirelanduk/nf-diffuser --input ./samplesheet.csv --outdir ./results -profile docker
```

This will launch the pipeline with the `docker` configuration profile. See below for more information about profiles.

Note that the pipeline will create the following files in your working directory:

```bash
work                # Directory containing the nextflow working files
<OUTDIR>            # Finished results in specified location (defined with --outdir, default: results)
.nextflow_log       # Log file from Nextflow
# Other nextflow hidden files, eg. history of pipeline runs and old logs.
```

If you wish to repeatedly use the same parameters for multiple runs, rather than specifying each flag in the command, you can specify these in a params file.

Pipeline settings can be provided in a `yaml` or `json` file via `-params-file <file>`.

> [!WARNING]
> Do not use `-c <file>` to specify parameters as this will result in errors. Custom config files specified with `-c` must only be used for [tuning process resource specifications](https://nf-co.re/docs/running/run-pipelines#configuring-pipelines), other infrastructural tweaks (such as output directories), or module arguments (args).

The above pipeline run specified with a params file in yaml format:

```bash
nextflow run samirelanduk/nf-diffuser -profile docker -params-file params.yaml
```

with:

```yaml title="params.yaml"
input: './samplesheet.csv'
outdir: './results/'
<...>
```

You can also generate such `YAML`/`JSON` files via [nf-core/launch](https://nf-co.re/launch).

### Updating the pipeline

When you run the above command, Nextflow automatically pulls the pipeline code from GitHub and stores it as a cached version. When running the pipeline after this, it will always use the cached version if available - even if the pipeline has been updated since. To make sure that you're running the latest version of the pipeline, make sure that you regularly update the cached version of the pipeline:

```bash
nextflow pull samirelanduk/nf-diffuser
```

### Reproducibility

It is a good idea to specify the pipeline version when running the pipeline on your data. This ensures that a specific version of the pipeline code and software are used when you run your pipeline. If you keep using the same tag, you'll be running the same version of the pipeline, even if there have been changes to the code since.

First, go to the [samirelanduk/nf-diffuser releases page](https://github.com/samirelanduk/nf-diffuser/releases) and find the latest pipeline version - numeric only (eg. `1.3.1`). Then specify this when running the pipeline with `-r` (one hyphen) - eg. `-r 1.3.1`. Of course, you can switch to another version by changing the number after the `-r` flag.

This version number will be logged in reports when you run the pipeline, so that you'll know what you used when you look back in the future. For example, at the bottom of the MultiQC reports.

To further assist in reproducibility, you can use share and reuse [parameter files](#running-the-pipeline) to repeat pipeline runs with the same settings without having to write out a command with every single parameter.

> [!TIP]
> If you wish to share such profile (such as upload as supplementary material for academic publications), make sure to NOT include cluster specific paths to files, nor institutional specific profiles.

## Core Nextflow arguments

> [!NOTE]
> These options are part of Nextflow and use a _single_ hyphen (pipeline parameters use a double-hyphen)

### `-profile`

Use this parameter to choose a configuration profile. Profiles can give configuration presets for different compute environments.

Several generic profiles are bundled with the pipeline which instruct the pipeline to use software packaged using different methods (Docker, Singularity, Podman, Shifter, Charliecloud, Apptainer, Conda) - see below.

> [!IMPORTANT]
> We highly recommend the use of Docker or Singularity containers for full pipeline reproducibility, however when this is not possible, Conda is also supported.

The pipeline also dynamically loads configurations from [https://github.com/nf-core/configs](https://github.com/nf-core/configs) when it runs, making multiple config profiles for various institutional clusters available at run time. For more information and to check if your system is supported, please see the [nf-core/configs documentation](https://github.com/nf-core/configs#documentation).

Note that multiple profiles can be loaded, for example: `-profile test,docker` - the order of arguments is important!
They are loaded in sequence, so later profiles can overwrite earlier profiles.

If `-profile` is not specified, the pipeline will run locally and expect all software to be installed and available on the `PATH`. This is _not_ recommended, since it can lead to different results on different machines dependent on the computer environment.

- `test`
  - A profile with a complete configuration for automated testing
  - Includes links to test data so needs no other parameters
- `docker`
  - A generic configuration profile to be used with [Docker](https://docker.com/)
- `docker_arm64`
  - On Apple Silicon, combine with `docker` to use the native arm64 MultiQC container (`-profile docker,docker_arm64`). Without this, MultiQC runs the amd64 image under Rosetta and skips static plot export.
- `singularity`
  - A generic configuration profile to be used with [Singularity](https://sylabs.io/docs/)
- `podman`
  - A generic configuration profile to be used with [Podman](https://podman.io/)
- `shifter`
  - A generic configuration profile to be used with [Shifter](https://nersc.gitlab.io/development/shifter/how-to-use/)
- `charliecloud`
  - A generic configuration profile to be used with [Charliecloud](https://charliecloud.io/)
- `apptainer`
  - A generic configuration profile to be used with [Apptainer](https://apptainer.org/)
- `wave`
  - A generic configuration profile to enable [Wave](https://seqera.io/wave/) containers. Use together with one of the above (requires Nextflow ` 24.03.0-edge` or later).
- `gpu`
  - Runs denoising and VAE decoding on a GPU: CUDA on NVIDIA GPUs, or MPS on Apple Silicon. Combine with `docker`, `singularity` or `apptainer` to pass the NVIDIA GPU through to the containers (e.g. `-profile gpu,docker`).
- `conda`
  - A generic configuration profile to be used with [Conda](https://conda.io/docs/). Please only use Conda as a last resort i.e. when it's not possible to run the pipeline with Docker, Singularity, Podman, Shifter, Charliecloud, or Apptainer.

### `-resume`

Specify this when restarting a pipeline. Nextflow will use cached results from any pipeline steps where the inputs are the same, continuing from where it got to previously. For input to be considered the same, not only the names must be identical but the files' contents as well. For more info about this parameter, see [this blog post](https://www.nextflow.io/blog/2019/demystifying-nextflow-resume.html).

You can also supply a run name to resume a specific run: `-resume [run-name]`. Use the `nextflow log` command to show previous run names.

### `-c`

Specify the path to a specific config file (this is a core Nextflow command). See the [nf-core website documentation](https://nf-co.re/usage/configuration) for more information.

## Custom configuration

### Resource requests

Whilst the default requirements set within the pipeline will hopefully work for most people and with most input data, you may find that you want to customise the compute resources that the pipeline requests. Each step in the pipeline has a default set of requirements for number of CPUs, memory and time. For most of the pipeline steps, if the job exits with any of the error codes specified [here](https://github.com/nf-core/rnaseq/blob/4c27ef5610c87db00c3c5a3eed10b1d161abf575/conf/base.config#L18) it will automatically be resubmitted with higher resources request (2 x original, then 3 x original). If it still fails after the third attempt then the pipeline execution is stopped.

To change the resource requests, please see the [max resources](https://nf-co.re/docs/running/configuration/nextflow-for-your-system#set-max-resources) and [customise process resources](https://nf-co.re/docs/running/configuration/nextflow-for-your-system#customize-process-resources) section of the nf-core website.

### Custom Containers

In some cases, you may wish to change the container or conda environment used by a pipeline steps for a particular tool. By default, nf-core pipelines use containers and software from the [biocontainers](https://biocontainers.pro/) or [bioconda](https://bioconda.github.io/) projects. However, in some cases the pipeline specified version maybe out of date.

To use a different container from the default container or conda environment specified in a pipeline, please see the [updating tool versions](https://nf-co.re/docs/running/configuration/nextflow-for-your-system#update-tool-versions) section of the nf-core website.

### Custom Tool Arguments

A pipeline might not always support every possible argument or option of a particular tool used in pipeline. Fortunately, nf-core pipelines provide some freedom to users to insert additional parameters that the pipeline does not include by default.

To learn how to provide additional arguments to a particular tool of the pipeline, please see the [customising tool arguments](https://nf-co.re/docs/running/configuration/nextflow-for-your-system#modifying-tool-arguments) section of the nf-core website.

### nf-core/configs

In most cases, you will only need to create a custom config as a one-off but if you and others within your organisation are likely to be running nf-core pipelines regularly and need to use the same settings regularly it may be a good idea to request that your custom config file is uploaded to the `nf-core/configs` git repository. Before you do this please can you test that the config file works with your pipeline of choice using the `-c` parameter. You can then create a pull request to the `nf-core/configs` repository with the addition of your config file, associated documentation file (see examples in [`nf-core/configs/docs`](https://github.com/nf-core/configs/tree/master/docs)), and amending [`nfcore_custom.config`](https://github.com/nf-core/configs/blob/master/nfcore_custom.config) to include your custom profile.

See the main [Nextflow documentation](https://www.nextflow.io/docs/latest/config.html) for more information about creating your own configuration files.

If you have any questions or issues please send us a message on [Slack](https://nf-co.re/join/slack) on the [`#configs` channel](https://nfcore.slack.com/channels/configs).

## Running in the background

Nextflow handles job submissions and supervises the running jobs. The Nextflow process must run until the pipeline is finished.

The Nextflow `-bg` flag launches Nextflow in the background, detached from your terminal so that the workflow does not stop if you log out of your session. The logs are saved to a file.

Alternatively, you can use `screen` / `tmux` or similar tool to create a detached session which you can log back into at a later time.
Some HPC setups also allow you to run nextflow within a cluster job submitted your job scheduler (from where it submits more jobs).

## Nextflow memory requirements

In some cases, the Nextflow Java virtual machines can start to request a large amount of memory.
We recommend adding the following line to your environment to limit this (typically in `~/.bashrc` or `~./bash_profile`):

```bash
NXF_OPTS='-Xms1g -Xmx4g'
```
