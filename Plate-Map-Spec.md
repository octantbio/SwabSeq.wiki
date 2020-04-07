# Basics

We've implemented a method for specifying experimental variables in plate format inside an Excel 2010+ workbook. Here are the basics:

- A "_constants" sheet specifies variables that are always constant across every plate.
- Each sheet specifies a variable and must contain the same plates as specified in the "_constants" sheet.
- All other sheets that start with "_" are ignored
- Plate names begin with "Plate" and specify single plates ("Plate2") or ranges of plates ("Plate1-3,5-7").

## Constants Sheet

![plate-maps_constants](https://user-images.githubusercontent.com/5787022/78623259-1aba2880-783c-11ea-956c-0891654b8522.PNG)

## Individual Plate Maps

![plate-maps_plate](https://user-images.githubusercontent.com/5787022/78623298-2f96bc00-783c-11ea-9457-8fd1be1ea8ee.PNG)

## Generating a Sample Sheet

We generate Illumina sample sheets from these plate maps for demultiplexing and analyzing the sequencing data. For example,

```
cd data/plate-maps/200402
../../../src/platemap2samp.py SARS-CoV-2_run04.xlsx
```

will generate `data/plate-maps/200402/SampleSheet.csv`, which should be copied to the Illumina run directory for demultiplexing.

# swab-seq specifics

Four variables are *absolutely required* to demultiplex the data and count each expected sequence:

- Plate
- assay (entries must match "assay" column in `data/barcode-map.csv`)
- index (*primer sequence* - will be reverse complemented)
- index2 (*primer* sequence* - will be reverse complemented for a NextSeq run)