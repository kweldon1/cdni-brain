# CDNI Software Tools — Pipelines

DCAN/CDNI-developed processing pipelines. For community pipelines, see [External Software Tools](external-pipelines.md).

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

    ### Preferred flags

    - `--freesurfer-license` — acquire and provide your own FreeSurfer license via [this form](https://surfer.nmr.mgh.harvard.edu/registration.html).
    - `--participant-label` — optional list of participant IDs to run. Does not include the `sub-` prefix.
    - `--session-id` — filter input dataset by session ID. Does not include `ses-`.
    - `--hyper-normalization-method` — intensity profile method: `ADULT_GM_IP`, `ROI_IPS`, or `NONE`. Default: `ADULT_GM_IP`.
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
