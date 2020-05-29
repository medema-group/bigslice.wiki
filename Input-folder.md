## Folder organization
To fully utilize its powerful features, BiG-SLiCE expects its input BGC files to be organized into **datasets** and **genomes**. A typical input folder may look like this:

> * input_folder/
>   * datasets.tsv
>   * dataset_1/
>     * genome_1A/
>       * genome_1A.region001.gbk
>       * genome_1A.region002.gbk
>       * ...
>     * genome_1B/
>       * ...
>     * ...
>   * dataset_2/
>     * genome_2A/
>       * ...
>     * ...
>   * dataset_3/
>     * genome_3A/
>       * ...
>     * ...
>   * taxonomy/
>     * taxonomy_dataset_1.tsv
>     * taxonomy_dataset_2.tsv
>     * ...

Further explanation of these folders and files can be seen below.
## datasets.tsv
**[note!!] this file needs to be _exactly named_ 'datasets.tsv', and to be placed at the input folder's _root folder_.** A metadata file describing all the information needed by BiG-SLiCE to define and parse all BGCs included in the input folder. This file should be formatted as a **tab-separated file (.tsv)**, its columns filled with the following information (on exactly the same order):

> 1. Dataset name
> 2. Path to dataset folder (relative to input folder's root folder)
> 3. Path to taxonomy file (see [<taxonomy_X.tsv> files](https://github.com/medema-group/bigslice/wiki/Input-folder#taxonomy_xtsv-files))
> 4. Description of the dataset

Lines starting with a hash symbol (#) will be skipped by the parser and can be used e.g. to define the table headers. A template [datasets.tsv file]() can also be downloaded from the code repository to serve as a starting point.

## <dataset_X> folders
Datasets are versatile grouping scheme that can be used to categorize the collection of genomes and BGCs used within BiG-SLiCE runs. For example, it can be used to group Metagenome-Assembled Genomes (MAGs) according to their sample sources. It can also be used to group genomes and MAGs based on their original publication articles in a meta-analysis study. Genome folders should be placed directly under each dataset's folder.

## <genome_X> folders & <genome_X.regionXXX.gbk> files
This would be the output folders produced by antiSMASH runs, containing either **'<genome_name>.regionXXX.gbk'** (for antiSMASH 5) or **'<genome_name>.regionXXX.gbk'** (for antiSMASH 4) files. Moreover, [MIBiG >= 2.0](https://mibig.secondarymetabolites.org/repository) files named **'BGCXXXXXXX.gbk'** (select 'Download GenBank summary file' on each entry's web page, or via the [bulk zipped download](https://mibig.secondarymetabolites.org/download) page) are also accepted. **_Make sure not to change these naming formats, as BiG-SLiCE relies on them to rapidly differentiate between clustergbks and the regular ones (i.e. genome files)._**

## <taxonomy_X.tsv> files
...