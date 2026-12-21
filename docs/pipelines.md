# Pipelines

This page outlines the recommended pipeline combinations, resource requirements, and usage for CDNI data processing.

To determine the exact resources needed to run each pipeline, see the [Resource Optimization](optimizing.md) page.

## Recommended pipeline combinations

| Population | Pipeline | Post-processing |
|---|---|---|
| **Infants** | [NiBabies](#nibabies-infant-fmriprep) (infant-fMRIPrep) | [XCP-D](#xcp-d) |
| **Children (≥4 yr) and adults** | [fMRIPrep](#fmriprep) | [XCP-D](#xcp-d) |
| **Legacy data** | [ABCD-BIDS](#abcd-bids-abcd-hcp-pipeline) (abcd-hcp-pipeline) | [XCP-D](#xcp-d) |

Note: the cutoff age for using an adult pipeline depends on the scope of the project.

## Recommended sbatch parameters (per subject / session)

| Pipeline | Time | CPUs | Memory | Tmp |
|---|---|---|---|---|
| [fMRIPrep](#fmriprep) | 24 hr | 32 | 240 GB | — |
| [NiBabies](#nibabies-infant-fmriprep) (infant-fMRIPrep) | 24 hr | 32 | 240 GB | — |
| [ABCD-BIDS](#abcd-bids-abcd-hcp-pipeline) | 48 hr | 8 | 80 GB | 100 GB |
| [XCP-D](#xcp-d) | 3 hr | 8 | 96 GB | — |
| [NHP 10.5T](#nhp-105t-abcd-bids-synth) | 48–96 hr | 8+ | 10 GB/CPU | — |
| [DCAN Infant](#dcan-infant-pipeline) | 72 hr | 8 | 80 GB | 100 GB |

!!! note
    NiBabies may need increased resources when JLF segmentation is enabled (`--segmentation-atlases-dir`). NHP walltime should be extended for sessions with more than 1 hour of functional data; max CPUs = 2× the number of functional runs. DCAN Infant consider 20 GB/CPU for functional runs longer than 10 minutes.

See [MSI partitions](partitions.md) to choose the appropriate partition based on your data and parameters.

All job specifications can increase or decrease based on the amount of data in your dataset. These are recommendations based on typical datasets with some buffer added. If your data is multi-echo or subjects have more than ~1 hour of data, you may need more resources. On average, fMRIPrep takes about 8 hours to run and XCP-D takes about 2 hours to run.

---

## Pipeline pages

??? note "fMRIPrep"

    - [fMRIPrep ReadTheDocs](https://fmriprep.org/en/stable/)
    - [fMRIPrep GitHub](https://github.com/nipreps/fmriprep)

    ### CDNI-recommended flags

    - `--cifti-output 91k` — CDNI standard output resolution
    - `--output-spaces MNI152NLin6Asym:res-2` — CDNI standard volume template space
    - `--nprocs 32` — set to match the number of CPUs in your sbatch job
    - `--omp-nthreads 3` — CDNI default; use `1` for deterministic outputs (also add `--skull-strip-fixed-seed` and `--random-seed <value>`)
    - `--project-goodvoxels` — prevent high-variance voxels from being projected to the surface
    - `-vv` — verbose logging, useful for troubleshooting

    If an error is encountered, check the [troubleshooting page](troubleshooting.md#nibabies-and-fmriprep).

    !!! warning "fMRIPrep < 25.2.4 distortion correction bug"
        Versions of fMRIPrep < 25.2.4 run with `--subject-anatomical-reference sessionwise` have a bug where distortion correction will not be applied to each session.

    ### Example command

    ```bash
    module load singularity

    singularity='which singularity'

    ${singularity} run --cleanenv \
    -B ${fmriprep_in}/input:/data:ro \
    -B ${fmriprep_out}/bcp_fmriprep_outputs:/out \
    -B /projects/standard/faird/shared/code/external/utilities/freesurfer_license/license.txt:/opt/freesurfer/license.txt \
    -B /tmp:/work \
    /projects/standard/faird/shared/code/external/pipelines/fmriprep/fmriprep_25.2.4.sif /data/out participant \
    --participant-label {subject_ID} \
    --cifti-output 91k \
    --omp-nthreads 3 \
    --clean-workdir \
    --project-goodvoxels \
    -vv \
    -w /work
    ```

??? note "NiBabies (infant-fMRIPrep)"

    - [NiBabies ReadTheDocs](https://nibabies.readthedocs.io/en/latest/)
    - [NiBabies GitHub](https://github.com/nipreps/nibabies)

    NiBabies is a robust pre-processing MRI and fMRI workflow that is part of the NiPreps family. NiBabies is designed and optimized for human infants between 0–2 years old. For in-depth usage information, see the [NiBabies usage page](https://nibabies.readthedocs.io/en/latest/usage.html).

    ### CDNI-recommended flags

    | Flag | CDNI Default | Notes |
    |------|-------------|-------|
    | `--derivatives` | `/derivatives` | Pass precomputed BIBSnet segmentation |
    | `--cifti-output` | `91k` | CDNI standard; 2mm grayordinate resolution |
    | `--output-spaces` | `MNI152NLin6Asym:res-2` | CDNI standard template space |
    | `--omp-nthreads` | `3` | Use `1` for deterministic outputs (see below) |
    | `--age-months` | Participant's age | Planned deprecation — prefer a [BIDS sessions or participants file](https://nibabies.readthedocs.io/en/latest/usage.html#participant-ages) |
    | `--norm-csf` | enabled | CDNI default for infant data |
    | `--multi-step-reg` | enabled | CDNI default for infant data |

    For deterministic outputs (identical results when rerun with same configuration), use `--omp-nthreads 1`, `--skull-strip-fixed-seed`, and `--random-seed <seed value>`.

    If an error is encountered, check the [troubleshooting page](troubleshooting.md#nibabies-and-fmriprep).

    ### Example command

    ```bash
    module load singularity

    singularity='which singularity'

    ${singularity} run --cleanenv \
    -B ${nibabies_in}/input/:/data:ro \
    -B ${nibabies_out}/nibabies_outputs/:/out \
    -B /projects/standard/faird/shared/code/external/utilities/freesurfer_license/license.txt:/opt/freesurfer/license.txt \
    -B ${tmp_dir}/work_dir/:/work \
    -B ${ext_derivs}/bibsnet_outputs/:/derivatives \
    /projects/standard/faird/shared/code/external/pipelines/nibabies/nibabies_25.1.1.sif /data /out participant \
    --participant-label {subject_ID} \ 
    --age-months {age} \
    --session-id {session_ID} \
    --derivatives /derivatives \
    --cifti-output 91k \
    --omp-nthreads 3 \
    --norm-csf \
    --multi-step-reg \
    -w /work
    ```

??? note "ABCD-BIDS (abcd-hcp-pipeline)"

    !!! warning "Use ABCD-BIDS for legacy data only"
        ABCD-BIDS should only be used when comparing against legacy data processed with that pipeline (e.g., ABCD, HCP). All newly collected datasets should be processed with fMRIPrep and XCP-D.

    - [abcd-hcp-pipeline ReadTheDocs](https://abcd-hcp-pipeline.readthedocs.io/en/latest/)
    - [abcd-hcp-pipeline GitHub](https://github.com/DCAN-Labs/abcd-hcp-pipeline)

    This pipeline provides an interface for processing BIDS-formatted MRI datasets using the DCAN-HCP pipeline and supporting modules including DCANBOLDProcessing and DCAN Executive Summary. For additional usage, see the [usage documentation](https://abcd-hcp-pipeline.readthedocs.io/en/latest/usage/).

    ### Preferred flags

    - `--freesurfer-license` — if using Docker or Singularity, acquire and provide your own FreeSurfer license via [this form](https://surfer.nmr.mgh.harvard.edu/registration.html).
    - `--participant-label` — optional list of participant IDs to run. The participant label does not include the `sub-` prefix.
    - `--stages` — specify a subset of stages to run. Valid stage names: `PreFreeSurfer`, `FreeSurfer`, `PostFreeSurfer`, `FMRIVolume`, `FMRISurface`, `DCANBOLDProcessing`, `ExecutiveSummary`, `CustomClean`.
    - `--ncpus` — number of cores to use for concurrent processing. Warning: causes ANTs and FreeSurfer to produce non-deterministic results.
    - `--custom-clean` — runs DCAN cleaning script after the pipeline completes to delete pipeline outputs based on the file structure specified in the custom-clean JSON.
    - `--bandstop` — parameters for motion regressor band-stop filter. Recommended for data acquired at >1 Hz (TR < 1 second). See [suggested filter ranges](https://xcp-d.readthedocs.io/en/latest/generalworkflow.html#id3).

    If an error is encountered, check the [troubleshooting page](troubleshooting.md#abcd-bids).

    ### Example command

    ```bash
    module load singularity
    singularity='which singularity'

    ${singularity} run --cleanenv --no-home \
    -B /projects/standard/faird/shared/code/external/utilities/freesurfer_license/license.txt:/opt/freesurfer/license.txt \
    -B ${BIDS_path}/input_data:/data:ro \
    -B ${out_path}/outputs:/out \
    /projects/standard/faird/shared/code/internal/pipelines/ABCD-BIDS/abcd-hcp-pipeline_latest.sif /data/out \
    --freesurfer-license=/opt/freesurfer/license.txt \
    --participant-label subject_ID \
    --stages "PreFreeSurfer:ExecutiveSummary" \
    --ncpus 8
    ```

??? note "XCP-D"

    - [XCP-D ReadTheDocs](https://xcp-d.readthedocs.io/en/stable/)
    - [XCP-D GitHub](https://github.com/PennLINC/xcp_d)

    XCP-D post-processes fMRIPrep, NiBabies, DCAN, and HCP outputs into denoised BOLD images, parcellated time series, and functional connectivity matrices.

    !!! warning "Do not use XCP-D smoothed outputs for analysis"
        XCP-D applies 6mm smoothing by default and outputs both smoothed and unsmoothed data. Use the **unsmoothed** outputs (`desc-denoised`) for all subsequent analyses.

    ### Mode selection

    XCP-D ≥ 0.8.0 requires a `--mode` flag that sets sensible defaults. Use:

    | Data type | Mode |
    |---|---|
    | Adults / children (fMRIPrep inputs) | `--mode abcd` |
    | Infants (NiBabies inputs) | `--mode hbcd` |
    | ABCD-BIDS outputs | `--mode abcd` with `--input-type dcan` |

    For the full list of flags each mode sets, see the [XCP-D modes documentation](https://xcp-d.readthedocs.io/en/latest/usage.html).

    ### CDNI-recommended flags

    Add these beyond the mode defaults:

    - `--smoothing 0` — disable smoothing to avoid confusion about which outputs to use
    - `--min-time 0` — set minimum good-frame seconds to 0 (default is 240 s / 4 min)
    - `--lower-bpf 0.009` — match the DCANBOLDProc default bandpass lower cutoff
    - `--motion-filter-type notch` with `--band-stop-min` and `--band-stop-max` — use notch filtering; calculate your dataset's respiratory artifact with [these tools](resp-rate.md) or use [estimated bandstop values](https://xcp-d.readthedocs.io/en/latest/workflows.html#motion-parameter-filtering-optional) based on age range
    - `-r 35-45` — infant head radius for FD computation (NiBabies inputs only; adult default is 50)

    If an error is encountered, check the [troubleshooting page](troubleshooting.md#xcp-d).

    ### Example command

    !!! warning "XCP-D < 0.11.0 surface resampling bug"
        XCP-D < 0.11.0 has a bug where fsLR32k surface resampling doesn't use the MSMsulc sphere when available, causing mismatches with fMRIPrep >= 23.2.0 and < 25.1.3. Use fMRIPrep ≥ 25 with XCP-D ≥ 0.11.0.

    Check this path for the most up to date version of XCP-D: `/projects/standard/faird/shared/code/external/pipelines/xcp_d`

    ```bash
    module load singularity
    singularity='which singularity'

    ${singularity} run --cleanenv \
    -B /projects/standard/faird/shared/code/external/utilities/freesurfer_license/license.txt:/opt/freesurfer/license.txt \ 
    -B ${fmriprep_dir}/processed/fmriprep/sub-${subj_id}_ses-${ses_id}:/fmriprep_out \
    -B ${xcpd_dir}/processed/sub-${subj_id}_ses-${ses_id}:/xcpd_out \
    -B ${xcpd_dir}/work_dir/sub-${subj_id}_ses-${ses_id}:/wkdir \
    /projects/standard/faird/shared/code/external/pipelines/xcp_d/xcp_d_0.12.0.sif \
    --mode abcd \
    --participant-label ${subj_id} \
    --omp-nthreads 3 \ 
    --smoothing 0 \
    --min-time 0 \
    --lower-bpf 0.009 \
    --motion-filter-type notch \
    --band-stop-min ${bandstopmin} \
    --band-stop-max ${bandstopmax} \
    -vv \
    -w /wkdir \
    /fmriprep_out /xcpd_out participant
    ```

    Some common post-processing analysis scripts expect certain file formats that differ from the default XCP-D outputs. It is recommended to include these commands after your XCP-D command:

    `/projects/standard/faird/shared/code/internal/utilities/xcpd2dcanmotion/run_xcpd2dcanmotion_on_func_dir.sh /path/to/sub/ses/func/`

    - Converts the motion.hdf5 file to a .mat file, which is an expected input to template matching.
    - Another script in this directory converts to .tsv: `convert_motion_hdf5_to_tsv.py`

    `/projects/standard/faird/shared/code/internal/utilities/interpolate_timeseries_from_xcpd9 subID sesID task /path/to/sub/ses/func`

    - Interpolates empty voxels from the midline (an artifact of the FreeSurfer version used in fMRIPrep), which is an expected input to template matching.
    - Do not include the `sub-` and `ses-` prefixes. The task input should be the condition of the data (e.g., rest, restNORDIC, MID, NBACK).

??? note "NHP 10.5T ABCD BIDS Synth"

    [NHP ABCD BIDS Synth GitHub](https://github.com/DCAN-Labs/nhp-abcd-bids-pipeline-synth)

    This pipeline processes macaque data collected from a 10.5T scanner from the zlab. Before running, check the [NHP Preprocessing page](nhp.md) for preprocessing steps to prepare the data. This pipeline uses a fork of the original NHP ABCD BIDS pipeline that incorporates synth distortion correction for 10.5T data. Read more about synth distortion [here](https://pubmed.ncbi.nlm.nih.gov/37023632/).

    ### Preferred flags

    - `--bandstop 12 18` — motion regressor band-stop filter for monkeys from mid-2021 onwards (respiratory rate controlled at 15 bpm)
    - `--t1-reg-method ANTS_NO_INTERMEDIATE` — registers T1w directly to reference using antsRegistrationSyN
    - `--hyper-normalization-method ROI_IPS` — adjusts the intensity profile of each ROI (GM, WM, CSF) separately
    - `--norm-gm-std-dev-scale 0.5` — scaling factor for GM voxels in the hypernormalized FreeSurfer T1w image
    - `--norm-csf-std-dev-scale 0.5` — scaling factor for CSF voxels in the hypernormalized FreeSurfer T1w image
    - `--norm-wm-std-dev-scale 0.5` — scaling factor for WM voxels in the hypernormalized FreeSurfer T1w image
    - `--single-pass-pial` — create pial surfaces in FreeSurfer with a single pass using hypernormalized T1w brain
    - `--make-white-from-norm-t1` — use normalized T1w volume as input to FreeSurfer's mris_make_surfaces when making white surfaces
    - `--multi-template-dir=` — directory for joint label fusion templates; each subfolder should contain `T1w_brain.nii.gz` and `Segmentation.nii.gz`
    - `--t1-brain-mask=` — path to mask file to apply instead of the default during PreliminaryMasking and PreFreeSurfer stages

    ### Example command

    ```bash
    module load singularity; singularity exec --cleanenv \
    -B /scratch.global/tmadison/macaque_masks:/masks \
    -B /projects/standard/faird/shared/code/internal/utilities/zlab_10p5T_nhp_processing/parcellations:/opt/dcan-tools/dcan_bold_proc/templates/parcellations \ 
    -B /projects/standard/faird/shared/code/external/utilities/freesurfer_license/license.txt:/opt/freesurfer/license.txt \
    -B /projects/standard/faird/shared/code/internal/utilities/zlab_10p5T_nhp_processing/MultiTemplates/MMU46011:/MultiTemplates \
    -B /path/to/inputs/nhp_in:/bids_input:ro \
    -B /path/to/outputs/nhp_out:/output \
    /projects/standard/faird/shared/code/internal/pipelines/nhp-ABCD-BIDS/nhp-abcd-bids-pipeline-synth_0.2.11.sif /entrypoint.sh /bids_input /output \
    --freesurfer-license=/opt/freesurfer/license.txt \
    --ncpus 2 \
    --multi-template-dir=/MultiTemplates \
    --tl-reg-method ANTS_NO_INTERMEDIATE \
    --hyper-normalization-method ROI_IPS \ 
    --norm-gm-std-dev-scale 0.5 \
    --norm-csf-std-dev-scale 0.5 \
    --norm-wm-std-dev-scale 0.5 \
    --single-pass-pial \
    --participant-label {SUBJECT_ID} \
    --t1-brain-mask=/masks/sub-{SUBJECT_ID}_ses-{SESSION_ID}_T1w_pre_mask_edit_dilM_ero.nii.gz \
    --make-white-from-norm-t1 \
    --bandstop 12 18
    ```

??? note "DCAN Infant Pipeline"

    [infant-abcd-bids-pipeline GitHub](https://github.com/DCAN-Labs/infant-abcd-bids-pipeline)

    This fMRI minimal preprocessing pipeline is based on Washington University's HCP Pipeline, with modifications to accommodate the developing infant brain. For a more in-depth description, see the [Infant Pipeline page](abcd-infant-abcd-bids-pipeline.md).

    Notable differences from the adult pipeline:

    - **Skull Stripping** — uses ANTs SyN registration; requires a T2w image because CSF intensity is better detected in T2w.
    - **Segmentation** — uses ANTs JointFusion; can use T1w or T2w depending on quality (default is T1w).
    - **Surface Reconstruction** — modified FreeSurfer steps: no hires, aseg generated from JLF, class means adjusted to fit T1w contrasts.

    Overview: fMRI → anatomical registration (no boundary-based registration; uses T2w to align). PreFreeSurfer, FreeSurfer, and PostFreeSurfer stages preprocess anatomical images; FMRIVolume and FMRISurface preprocess functional images.

    ### Preferred flags

    - `--freesurfer-license` — acquire and provide your own FreeSurfer license via [this form](https://surfer.nmr.mgh.harvard.edu/registration.html).
    - `--participant-label` — optional list of participant IDs to run. Does not include the `sub-` prefix.
    - `--session-id` — filter input dataset by session ID. Does not include `ses-`.
    - `--hyper-normalization-method` — intensity profile method for the hyper-normalization step in FreeSurfer: `ADULT_GM_IP`, `ROI_IPS`, or `NONE`. Default: `ADULT_GM_IP`.
    - `--ncpus` — number of cores for concurrent processing. Warning: causes ANTs and FreeSurfer to produce non-deterministic results.
    - `--stage` — specify a subset of stages to run. Valid stage names: `PreFreeSurfer`, `FreeSurfer`, `PostFreeSurfer`, `FMRIVolume`, `FMRISurface`, `DCANBOLDProcessing`, `ExecutiveSummary`, `CustomClean`.

    For further information on flags, see the [Infant Pipeline page](abcd-infant-abcd-bids-pipeline.md#pipeline-optional-flags-and-example).

    If an error is encountered, see the [troubleshooting page](troubleshooting.md#infant-abcd-bids-pipeline-dcan-infant-pipeline).

    ### Example command

    ```bash
    singularity run --cleanenv \
    -e \
    -B ${data_dir}:/bids_input \ 
    -B ${OUTPUT_DIR}:/output \
    -B ${FS_LICENSE}/license.txt:${lic_loc} \
    -B ${TEMPLATE_BIND}:/opt/pipeline/global/templates \ 
    ${infant_abcd_bids_pipeline} \ 
    --freesurfer-license ${lic_loc} \ 
    --participant-label ${subj_id} \ 
    --session-id ${ses_id} \
    --hyper-normalization-method ${HNM} \ 
    --ncpus ${NCPUS} \
    /bids_input \ 
    /output
    ```

??? note "BIBSnet"

    - [BIBSnet ReadTheDocs](https://bibsnet.readthedocs.io)
    - [BIBSnet GitHub](https://github.com/DCAN-Labs/BIBSnet)

    BIBSnet is a segmentation pipeline for infant brain MRI, including stages `prebibsnet`, `bibsnet`, and `postbibsnet`.

    !!! warning
        Do not run BIBSnet outside of the container.

    ### Example command

    ```bash
    /usr/bin/singularity run --nv \
    -B /path/to/input/:/input \
    -B /path/to/output/:/output \
    -B /path/to/working/directory/:/work \
    /projects/standard/faird/shared/code/internal/pipelines/bibsnet_container/bibsnet_v3.0.0.sif \
    /input /output participant -start prebibsnet -end postbibsnet -v \
    --participant-label ${subject_id} \
    -w /work
    ```

    For troubleshooting information, see the [Testing BIBSnet page](bibsnet-testing.md).

??? note "Task Pipeline"

    [Task Pipeline GitHub](https://github.com/DCAN-Labs/abcd-bids-tfmri-pipeline)

    This pipeline performs level 1 and 2 analyses of fMRI dtseries data.

    ### Example command

    ```bash
    fsl_dir=/home/software/fsl/bin/
    subject_ID=sub-ABCDEFGH
    session_ID=ses-QRSTUV
    task_name=my_task
    study_dir=/home/users/shared/data/my_study
    wb_command=/home/software/workbench/bin/wb_command
    events_dir=/home/users/shared/data/task_events/
    wrapper_dir=.

    python3 pipeline_wrapper.py --subject ${subject_ID} --ses ${session_ID} --study-dir ${study_dir} --task ${task_name} --events-dir ${events_dir} --fsl-dir ${fsl_dir} --wb-command ${wb_command} --wrapper-location ${wrapper_dir}
    ```

??? note "CABINET"

    [CABINET GitHub](https://github.com/DCAN-Labs/CABINET)

    CABINET is a tool for running multiple containers together in sequence. If you need to repeatedly run multiple containers back to back, consider using CABINET. You will need to construct a parameter JSON file to tell CABINET how to run your containers. For examples, see the [CABINET repository on GitHub](https://github.com/DCAN-Labs/CABINET).

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
