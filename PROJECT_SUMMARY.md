# CDNI's Brain — Project Summary

**Live site:** https://cdnis-brain.readthedocs.io  
**Beta site:** https://cdnis-brain-beta.readthedocs.io/en/beta/  
**GitHub:** https://github.com/kweldon1/cdni-brain  
**DOI:** [10.5281/zenodo.8161443](https://doi.org/10.5281/zenodo.8161443)

## What It Is

CDNI's Brain is the internal handbook for the **Center for Developmental NeuroImaging (CDNI)** at the University of Minnesota. It is written by and for lab members, covering CDNI-specific workflows, data processing pipelines, coding practices, analysis tools, and lab resources.

The site is built with **MkDocs** using the **Material theme** with CDNI navy branding. It is hosted on ReadTheDocs.

## Who It's For

- New lab members onboarding to MSI and neuroimaging workflows
- Researchers running preprocessing and processing pipelines
- Developers building or maintaining lab tools and containers
- Anyone needing a reference for CDNI-specific practices on MSI

## Site Structure

| Section | Contents |
|---|---|
| **Overview** | Home, About, Lab Tools (Basecamp, Slack, Presentations), CDNI Website, Recommended Software & Courses, Zenodo, PHI Guide, Contributors, References |
| **A-Z Data Processing Guide** | Structured 3-week workshop curriculum for new members |
| **Getting Started** | Connecting to MSI, bashrc setup, common problems, neuroimaging data types, DICOM-to-BIDS conversion, BIDS validation, cdniproc |
| **Data Processing** | Modality index; Preprocessing (NORDIC, ANTS, deidentification, infant QA, NHP, respiration); Processing pipelines (fMRIPrep, ABCD-BIDS, XCP-D, NHP 10.5T, NiBabies, DCAN Infant, BIBSnet, task pipeline); Postprocessing & QC (status, error query, BrainSwipes); Troubleshooting |
| **Analysis and Visualization** | Functional connectivity (cifti matrices, seed maps, regression, template matching, precision mapping, BWAS); Visualization (Figure Maker, Skinny Plot, connectivity matrices, Connectome Workbench, NIfTI viewers, DICOM viewers) |
| **Data Transfer** | General transfer guide, Globus, Naxos, Box |
| **MSI Resources** | HPC overview, storage tiers (Tier 1/S3/buckets/s5cmd), modules, SLURM (nodes, commands, job submission, bash scripting, cronjobs, optimization) |
| **Developer Tools** | VS Code, Miniconda, versioning, containers (pulling & building), coding standards, Git/GitHub, nnUNet (GUI/CLI training, inference, MR image translation) |

## Technical Stack

- **Generator:** MkDocs
- **Theme:** Material for MkDocs (custom CDNI navy primary color)
- **Extensions:** admonition, pymdownx superfences/details/highlight, tables, TOC with permalinks
- **Plugins:** search
- **Hosting:** ReadTheDocs
- **Source:** ~80+ Markdown files in `docs/`
