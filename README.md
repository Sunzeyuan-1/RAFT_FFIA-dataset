# RAFT-FFIA: Multi-Environment Fish Feeding Intensity Assessment Benchmark

This repository provides the dataset materials and evaluation split
files for the multi-environment Fish Feeding Intensity Assessment
(FFIA) benchmark introduced in:

> **RAFT: A Region-Aware Frequency Transformer for Multi-Environment
> Fish Feeding Intensity Assessment**

The benchmark is designed to evaluate FFIA models under heterogeneous
aquaculture conditions, including variations in illumination, water
turbidity, camera viewpoint, background appearance, and scene layout.

The complete benchmark contains **37,271 images** from **six
aquaculture environments**, covering indoor recirculating tanks,
freshwater ponds, offshore net pens, laboratory settings, and
real-world aquaculture facilities.

Due to data ownership and access considerations, this repository
currently provides:

1. reorganized data derived from two existing public FFIA datasets;
2. unified annotations and file-index information;
3. data split files for the three evaluation protocols;
4. instructions for requesting access to the non-public real-world
   aquaculture data.

---

## 1. Data Availability

The benchmark contains data from two types of sources.

### 1.1 Public-Source Data

The public-source portion of the benchmark is derived from the
following datasets:

- [AV-FFIA](https://github.com/FishMaster93/U-FFIA)
- [AFFIA3K](https://github.com/FishMaster93/AFFIA3K)

The corresponding samples were reorganized under a unified file
structure and label space for the multi-environment FFIA benchmark.
The released public-source data, annotations, and split files are
available in this repository.

The original datasets remain subject to the licenses, usage
conditions, and citation requirements specified by their respective
authors. Users of the reorganized data should cite both the original
datasets and the RAFT paper.

Our dataset can be found at: https://zenodo.org/

### 1.2 Real-World Aquaculture Data

The remaining environments were recorded at real aquaculture
facilities under practical operating conditions.

These images are not directly downloadable from this repository.
Researchers may request access for non-commercial academic research
by email.

To request access, please contact:

- **Email:** ``
- **Suggested subject:** `Request for Multi-Environment FFIA Dataset`
