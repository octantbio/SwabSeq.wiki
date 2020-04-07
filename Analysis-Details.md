## Directory Structure

The `swab-seq` directory is set up as follows:

```
swab-seq
├── analyses
│   └── < notebooks, .Rmd's, etc broken out into unique folders >
├── data
│   ├── barcode-map.csv
│   ├── plate-maps
│   │   ├── 200402_run04
│   │   │   ├── SARS-CoV-2_run04.xlsx
│   │   │   ├── SampleSheet.csv
│   │   ├── < experimental setup folders >
│   ├── seq-runs
│   │   |── 200402_NB552046_0038_AHLHM2BGXF
│   │   │   ├── SampleSheet.csv
│   │   │   └── *.fastq.gz
│   │   └── < sequencing data to process >
├── docker
│   └── Dockerfile
├── Makefile
├── pipeline
│   ├── 200402_NB552046_0038_AHLHM2BGXF
│   └── < intermediate files >
├── README.md
├── results
│   ├── 200402_NB552046_0038_AHLHM2BGXF
│   └── < processed data and qc results >
└── src
    └── < scripts, libraries, etc >
```

Our `Makefile` is set up to detect and process de-multiplexed fastq's in the `data/seq-runs/` folder. Any intermediate steps and results are associated with the folder name within `data/seq-runs/`. We recommend using a unique identifier (such as those supplied by your Illumina instrument as shown above) for your folder names.

### Populating Data Folders

#### Experimental Setup / Plate Maps

Each folder within `data/plate-maps/` should contain a plate map for one experiment, in Microsoft Excel 2010+ format (please see our plate map spec [here][1]).

While we have provided the `SampleSheet.csv` for processing the example plate map in `data/plate-maps/200402`, you will need to generate a sample sheet from the plate map for any subsequent experiments, like this:

```
cd data/plate-maps/200402_run04
../../../src/platemap2samp.py SARS-CoV-2_run04.xlsx
```

This will generate `SampleSheet.csv` in the current working directory. You will then use this sample sheet to demultiplex the sequencing data.

[1]:https://github.com/octantbio/swab-seq/wiki/Plate-Map-Spec

#### Sequencing Data

Each folder within `data/seq-runs` must contain two things:

- de-multiplexed fastq's (that are Gzipped!)
- SampleSheet.csv

We've provided a tool `src/link-data.py` that will automatically parse Illumina sequencing directories for the de-multiplexed fastq's and the SampleSheet, and create symlinks to them in a properly named folder

```
cd data/seq-runs
../../src/link-data.py /PATH/TO/RAW-DATA/run-id
```

In addition, `link-data.py` will ignore any reads that couldn't be de-multiplexed (`Undetermined*.fastq.gz`). 

You can also manually copy the relevant files over.

## Running the Analysis

### Spinning up docker

First, spin up a new docker container

```
docker run -d --rm \
  -e PASSWORD=[YOUR_PASSWORD] \
  -p 8787:8787 \
  -v /PATH/TO/SWAB-SEQ_DIR:/home/rstudio/swab-seq \
  -v /PATH/TO/RAW-DATA:/PATH/TO/RAW-DATA \
  -e USERID="$(id -u [USER_NAME])" \
  -e UMASK=0002 \
  --name [CONTAINER_NAME] \
  swab-seq:latest
```

Where `/PATH/TO/RAW-DATA` is the path to wherever your raw sequencing data is stored. This is needed to ensure the symlinks from `src/link-data.py` are valid. If you copied the data over, you can remove that line.

### Process the Data

Now that we've created a docker container, we can drop into it

```
docker exec -it --user rstudio [CONTAINER_NAME] /bin/bash
```

This will expose a bash shell where you can navigate to the `swab-seq` folder

```
cd swab-seq
```

Now we can process our data with `make`

```
make all
```

This will process any new sequencing runs in the `data/seq-runs/` folder, or those that have been modified. Alternatively, you can run specific analyses with

```
make results/[ILLUMINA_RUN_ID]/results.tsv.gz
```

### Analyzing the Results

#### Accessing RStudio

You can drop into an RStudio session by pointing your browswer to `localhost:8787`. You should see a login screen that you can access with

```
username: rstudio
password: [YOUR_PASSWORD]
```

If you are running the docker image on a remote instance, you can access RStudio either by pointing your browser to `your.ip.address:8787` or by setting up an `ssh` tunnel from your local machine

```
ssh -N -L 8787:localhost:8787 [USER_NAME]@[your.ip.address]
```

and then pointing your browser to `localhost:8787`.

#### Accessing JupyterLab

If you prefer Python to R, we've also included JupyterLab (along with some basic packages - pandas, scikit-learn, etc). Like before, we'll first spin up a docker image:

```
docker run -d --rm \
  -e PASSWORD=[YOUR_PASSWORD] \
  -p 8787:8787 \
  -p 8888:8888 \
  -v /PATH/TO/SWAB-SEQ_DIR:/home/rstudio/swab-seq \
  -e USERID="$(id -u [USER_NAME])" \
  -e UMASK=0002 \
  --name [CONTAINER_NAME] \
  swab-seq:latest
```

the only difference being that JupyterLab binds port `8888`, so we have to specify it with `-p 8888:8888`.

Next, drop into the docker container

```
docker exec -it --user rstudio [CONTAINER_NAME] /bin/bash
```

From that shell we can activate JupyterLab

```
jupyter lab
```

and follow the directions.

If you are planning on running JupyterLab from a server, add the `--no-browser` and ` --ip=0.0.0.0` arguments to the above command. If you are having trouble accessing the interface try the suggestions [in this thread](https://github.com/ipython/ipython/issues/6193).
