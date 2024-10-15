# Introduction

## What is IQ?
IQ is a molecular network-based spectral annotation novelty index developed for prioritizing samples according to the probability of finding novel chemistry using mass spectrometry. IQ uses three key network metrics: Library match score (MQS) for annotated nodes, cosine values between annotated and unannotated nodes (COS), and the proportion of unannotated nodes.

<img src="https://github.com/user-attachments/assets/b36091d4-e90d-4cd0-93ea-7eb0f3639ebb" width="400">


## What is IQ-NP?
IQ calculates a novelty index based on a spectral annotation using a spectrum library (e.g. [GNPS](https://gnps.ucsd.edu/ProteoSAFe/libraries.jsp)). However, this index does not distinguish the biological function of the reference compound. For example, it does not discriminate between basal or specialized metabolism. Suppose the interest is the discovery of new natural products. In that case, IQ-NP will filter out spectral annotations corresponding to compounds deposited in curated databases such as [NPAtlas](https://www.npatlas.org/) and calculate a novelty index using only specialized metabolites as reference. 