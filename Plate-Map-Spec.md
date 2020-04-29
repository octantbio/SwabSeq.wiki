# Basics

We've implemented a method for specifying experimental variables in plate layout format inside an Excel 2010+ workbook. Here are the basics:

- A "_constants" sheet specifies variables that are always constant across every plate. The "Plate" column is required.
- Each sheet specifies a variable and must contain the same plates as specified in the "_constants" sheet.
- All other sheets that start with "_" are ignored
- Plate names begin with "Plate" and specify single plates ("Plate2") or plate ranges ("Plate1-3,5-7").

## Constants Sheet

![plate-maps_constants](https://user-images.githubusercontent.com/5787022/78730818-c58d1e00-78f2-11ea-9b7f-14b21ef484f4.PNG)

The "_constants" sheet defines the plates present in the experiment and any variable that takes a constant value within each plate. For example, in the experiment above, all samples from Plate1 were reverse transcribed at 64 degrees, while those from Plate 2 were RT'ed at 55 degrees.

## Individual Plate Maps

![plate-maps_plate](https://user-images.githubusercontent.com/5787022/80647248-032d2480-8a23-11ea-8b4f-801955b3f2da.png)

If values for a variable change within any plate, that variable must be specified in its own sheet in plate layout format. In the example above, the values for variables "i7," "i5," "Twist_RNA_copies," etc. are specified for each well of each plate. Because the values for "i7" were the same for plates 1 and 2, they can be specified with a plate named "Plate1-2."

## Generating a Sample Sheet

We generate Illumina sample sheets from these plate maps for demultiplexing and analyzing the sequencing data. For example,

```
cd data/plate-maps/200402
../../../src/platemap2samp.py SARS-CoV-2_run04.xlsx
```

will prompt you for the header information (name, run name, date, type of sequencer) and generate `data/plate-maps/200402/SampleSheet.csv`. This file should be copied to the Illumina run directory for demultiplexing.

# Using with SwabSeq

Four variables are *absolutely required* to demultiplex the data and count each expected sequence:

- Plate
- bc_set (entries must match "bc_set" column in `data/barcode-map.csv`)
- i7 (*i7 index sequence* - will be reverse complemented in the sample sheet)
- i5 (*i5 index sequence* - will be reverse complemented in the sample sheet for a NextSeq run)

NOTE: if there are multiple i5 and i7 index sequences per well, specify them as pairs of variables like so: i5_1, i7_1, i5_2, i7_2, etc. Each sequence pair with the same suffix will be treated as a unique dual index (and in downstream processing, all reads from the same well will be combined).

The downstream R analyses require additional variables specifying, for example, the number of copies of viral standards and spike-ins.