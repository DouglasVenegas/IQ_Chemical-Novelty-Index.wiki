IQ aims to use the same GNPS terminology. (See [GNPS Protocol](https://doi.org/10.1038/s41596-020-0317-5))

## Definitions 

**Annotation**: The process of attributing a putative chemical structure to a detected molecule. The level of annotations from spectral matches are considered level 2 or 3. (See [metabolite identification confidence](https://doi.org/10.1007/s13361-016-1469-y)).

**Dereplication**: Rapid identification of previously characterized (known) molecules.

**MS/MS**: Abbreviation for tandem mass spectrometry, which defines a technique in which mass-selected ions are subjected to a second mass spectrometric analysis. In the first stage, also referred to as MS1, precursor ions are formed and detected. In the second stage, also referred to as MS2, precursor ions are fragmented, resulting in a spectral fingerprint.

**Molecular networking**: A computational approach that organizes MS2 data on the basis of spectral similarity, from which we can infer relationships in chemical structures. (See [Molecular networks generation via spectral alignment](https://doi.org/10.1073/pnas.1203689109))

**Spectral similarity**: The likeness of MS2 spectra on the basis of all or some of the following: precursor ion, fragment ions, and relative intensities of these peaks. Structurally related molecules tend to exhibit similar fragmentation. In molecular networking, spectral similarity is calculated through a modified cosine score that considers the parent mass differences in the product ions for alignment.

**MS-Cluster**: An algorithm used by GNPS to collapse nearly identical MS2 spectra with the same precursor ion m/z into a single consensus spectrum. (See [MS-Clustering algorithm](https://doi.org/10.1021/pr070361e))

**Cosine score**: A value that represents the MS2 spectral similarity between two nodes in a molecular network, where a cosine score of 1 represents identical spectra and a cosine score of 0 denotes no similarity at all. The cosine score takes into account precursor ion, fragment ions, and peak intensities.

**Node**: A consensus cluster of identical MS2 spectra, or a single MS2 spectrum if cluster size is 1.

**Edge**: A line connecting nodes that represents related but not identical MS2 spectra on the basis of a cosine similarity score.