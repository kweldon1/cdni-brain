# External Software Tools — Pipelines

Community-developed pipelines used at CDNI. For CDNI-developed tools, see [CDNI Software Tools](cdni-pipelines.md).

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

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
