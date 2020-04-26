## Directory Structure

The `SwabSeq` directory is set up as follows:

```
SwabSeq
├── analyses
│   └── example
│   │   └── example-analysis.Rmd
│   │   └── example-analysis.md
│   └── < notebooks, .Rmd's, etc broken out into unique folders >
├── data
│   ├── barcode-map.csv
│   ├── plate-maps
│   │   ├── example
│   │   │   ├── example-plate-map.xlsx
│   │   │   ├── SampleSheet.csv
│   │   ├── < experimental setup folders >
│   ├── seq-runs
│   │   |── example
│   │   │   ├── SampleSheet.csv
│   │   │   └── *.fastq.gz
│   │   └── < sequencing data to process >
├── docker
│   └── Dockerfile
├── Makefile
├── pipeline
│   ├── example
│   │   └── < sequence count files >
├── preliminary_development
│   └── < data, .Rmd's, etc. from our initial development >
├── README.md
└── src
    └── < scripts, libraries, etc >
```

Our `Makefile` is set up to detect and process de-multiplexed fastq's in the `data/seq-runs/` folder. Any intermediate steps and results are associated with the folder name within `data/seq-runs/`. We recommend using a unique identifier (such as those supplied by your Illumina instrument as shown above) for your folder names.

### Populating Data Folders

#### Barcode Map

The `data` folder comes pre-loaded with `barcode-map.csv`, which defines sets of expected PCR amplicon target sequences. You will need to add to it if you design primers other than the ones we used (please see details [here][2]).

#### Experimental Setup / Plate Maps

Each folder within `data/plate-maps/` should contain a plate map for one experiment, in Microsoft Excel 2010+ format (please see our plate map spec [here][1]).

While we have provided the `SampleSheet.csv` for processing the example plate map in `data/plate-maps/200402`, you will need to generate a sample sheet from the plate map for any subsequent experiments, like this:

```
cd data/plate-maps/example
../../../src/platemap2samp.py example-plate-map.xlsx
```

This will prompt you for some basic information about the sequencing run you will be performing (e.g. what instrument, number of reads, etc.). Fill those out according to your needs. After you will see `SampleSheet.csv` in the current working directory. 

You can provide that SampleSheet to your Illumina instrument. Alternatively, you can run the machine in manual mode and demultiplex _ex post facto_ with Illumina's [bcl2fastq utility](https://support.illumina.com/sequencing/sequencing_software/bcl2fastq-conversion-software.html).

[1]:https://github.com/octantbio/SwabSeq/wiki/Plate-Map-Spec
[2]:https://github.com/octantbio/SwabSeq/wiki/Barcode-Map-Spec

#### Sequencing Data

Each folder within `data/seq-runs` must contain two things:

- de-multiplexed fastq's (that are Gzipped!)
- SampleSheet.csv

We've provided the tool `src/link-data.py` that will automatically parse Illumina sequencing directories for the de-multiplexed fastq's and the SampleSheet, and create symlinks to them in a properly named folder

```
cd data/seq-runs
../../src/link-data.py /PATH/TO/RAW-DATA/[ILLUMINA_RUN_ID}
```

In addition, `link-data.py` will ignore any reads that couldn't be de-multiplexed (`Undetermined*.fastq.gz`). 

Alternatively, you can manually copy the relevant files over.

## Running the Analysis

### Spinning up docker

First, spin up a new docker container

```
docker run -d --rm \
  -e PASSWORD=[SOME_PASSWORD] \
  -p 8787:8787 \
  -v /PATH/TO/SWAB-SEQ_DIR:/home/rstudio/SwabSeq \
  -v /PATH/TO/RAW-DATA:/PATH/TO/RAW-DATA \
  -e USERID="$(id -u [USER_NAME])" \
  -e UMASK=0002 \
  --name [CONTAINER_NAME] \
  swab-seq:latest
```

Where `/PATH/TO/RAW-DATA` is the path to wherever your raw sequencing data is stored. This is needed to ensure the symlinks from `src/link-data.py` are valid. If you copied the data over, you can remove that line.

The flags perform the following:

```
-d -- run the container in the background
--rum -- remove the container when it exits
-e PASSWORD=... -- set a password for the Rstudio login (required by Rstudio)
-p 8787:8787 -- bind the container's port to the host (effectively exposes 8787)
-v -- mount [TARGET DIR]:[PATH DIR] (effectively exposes [TARGET DIR] to the container)
-e USERID=... -- ensures that files modified from within the container will belong to you
-e UMASK=... -- ensures files modified from within the container will have proper permissions
--name=... -- name your container something
swabseq:latest -- run the latest version of the swabseq container
```

### Process the Data

Now that we've created a docker container, we can drop into it

```
docker exec -it --user rstudio [CONTAINER_NAME] /bin/bash
```

This will expose a bash shell where you can navigate to the `SwabSeq` folder

```
cd SwabSeq
```

Now we can process our data with `make`

```
make all
```

This will process any new sequencing runs in the `data/seq-runs/` folder, or those that have been modified. Alternatively, you can run specific analyses with

```
make pipeline/[ILLUMINA_RUN_ID]/starcode.csv
```

### Analyzing the Results

#### Accessing RStudio

You can drop into an RStudio session by pointing your browswer to `localhost:8787`. You should see a login screen that you can access with

```
username: rstudio
password: [SOME_PASSWORD]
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
  -v /PATH/TO/SWAB-SEQ_DIR:/home/rstudio/SwabSeq \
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
