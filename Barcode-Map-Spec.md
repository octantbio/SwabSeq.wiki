## Basics

To analyze the sequencing data from SwabSeq, we need to specify the sequences we expect to observe in the PCR amplicons. More details are provided on those sequences [here](https://www.notion.so/Oligo-and-Amplicon-Sequences-07aa424fe8fa47d1be6930c5d8078dff).

The file `data/barcode-map.csv` contains this basic information in a format and location that the software recognizes. Its format is shown here:

![barcode-map](https://user-images.githubusercontent.com/5787022/78730821-c7ef7800-78f2-11ea-8bf1-faf9eb08a7a2.png)

**Column definitions**

- sequence: expected amplicon target sequence
- target: high-level identify of the sequence (SARS-CoV-2, RNAse P, spike-in)
- amplicon: identity of the sequence (specific SARS-CoV-2 sequence N1 or S2, RNAse P, specific spike-in sequence for N1 or S2)
- bc_set: defines barcode "sets" for matching each sample well to its respective expected barcodes. While the "N1_RPP30_no-contam" and "S2_RPP30_no-contam" barcode sets only contain viral, spike, and RPP30 target sequences for their respective target sequences (N1 or S2), the "N1_S2_RPP30" barcode set combines these barcodes together, enabling us to characterize cross-contamination between the primers as the result of synthesis issues.

## Modifying

To add a new set of barcode sequences to the barcode map, append them with a new, unique "bc_set." This will then be matched to the well-level data encoded in the plate map (see spec [here][1]) for the experiment that used that new bc_set.

[1]:https://github.com/octantbio/SwabSeq/wiki/Plate-Map-Spec