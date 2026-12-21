# Recommended Pipeline Combinations

This page outlines recommended pipeline combinations and resource requirements for CDNI data processing. For pipeline usage details, see the [External Software Tools](external-pipelines.md) and [CDNI Software Tools](cdni-pipelines.md) pages.

To determine the exact resources needed to run each pipeline, see the [Resource Optimization](optimizing.md) page.

## Recommended pipeline combinations

| Population | Pipeline | Post-processing |
|---|---|---|
| **Infants** | [NiBabies](external-pipelines.md) (infant-fMRIPrep) | [XCP-D](external-pipelines.md) |
| **Children (≥4 yr) and adults** | [fMRIPrep](external-pipelines.md) | [XCP-D](external-pipelines.md) |
| **Legacy data** | [ABCD-BIDS](cdni-pipelines.md) (abcd-hcp-pipeline) | [XCP-D](external-pipelines.md) |

Note: the cutoff age for using an adult pipeline depends on the scope of the project.

## Recommended sbatch parameters (per subject / session)

| Pipeline | Time | CPUs | Memory | Tmp |
|---|---|---|---|---|
| [fMRIPrep](external-pipelines.md) | 24 hr | 32 | 240 GB | — |
| [NiBabies](external-pipelines.md) (infant-fMRIPrep) | 24 hr | 32 | 240 GB | — |
| [ABCD-BIDS](cdni-pipelines.md) | 48 hr | 8 | 80 GB | 100 GB |
| [XCP-D](external-pipelines.md) | 3 hr | 8 | 96 GB | — |
| [NHP 10.5T](cdni-pipelines.md) | 48–96 hr | 8+ | 10 GB/CPU | — |
| [DCAN Infant](cdni-pipelines.md) | 72 hr | 8 | 80 GB | 100 GB |

!!! note
    NiBabies may need increased resources when JLF segmentation is enabled (`--segmentation-atlases-dir`). NHP walltime should be extended for sessions with more than 1 hour of functional data; max CPUs = 2× the number of functional runs. DCAN Infant consider 20 GB/CPU for functional runs longer than 10 minutes.

See [MSI partitions](partitions.md) to choose the appropriate partition based on your data and parameters.

All job specifications can increase or decrease based on the amount of data in your dataset. These are recommendations based on typical datasets with some buffer added. If your data is multi-echo or subjects have more than ~1 hour of data, you may need more resources. On average, fMRIPrep takes about 8 hours to run and XCP-D takes about 2 hours to run.

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
