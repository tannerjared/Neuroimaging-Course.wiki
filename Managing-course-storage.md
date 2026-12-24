# Managing course storage

With a class, a small extra copy per person can become a large amount of data. Keep shared inputs in the class data directory and keep your own scripts, working files, and results in one student directory.

## Before copying anything

The examples use these locations:

```text
/blue/psb4353c/share/
├── data/                       Shared inputs and software
│   ├── Module3/
│   ├── Module7/
│   ├── Module10/
│   └── neurotools/
└── students/
    └── YOUR_GATORLINK/          Your work
        ├── Module3/
        ├── Module5/
        ├── Module6/
        ├── Module7/
        ├── Module9/
        └── Module10/
```

Every module on this wiki uses `/blue/psb4353c/share/students/$USER`. If the instructor has approved a different directory for you, keep using it and update the example paths. Do not create a second copy just to match a tutorial. In a Bash Terminal, `$USER` expands to your Gatorlink ID. In a GUI path field, type your actual ID.

1. Run `pwd` and check where you are before copying, extracting, or running a script.
2. Set up only the module you are starting. Do not copy the entire class directory or all `Module*` directories.
3. Run a module's setup once. If a setup block says the destination already exists, inspect and reuse it. Do not rename it to `old`, `backup`, or `copy` just to rerun setup.
4. If setup was interrupted, ask for help with that existing folder. A partially created folder is not proof that setup finished.
5. Open an existing project when continuing work. Before resubmitting a job, check its log and `squeue -u "$USER"`.
6. Copy small scripts and design files when you need to edit them. Use shared containers and software from their existing locations.

The written setup instructions on each module page are complete and current. The optional videos linked on some pages were recorded in earlier years and may show whole-folder copying or different paths; do not follow them for setup.

## What needs a private copy?

| Module | Use existing or shared data | Keep in your own workspace |
|---|---|---|
| [3: FreeSurfer](Module-3-FreeSurfer-on-HiPerGator) | Shared extracted DICOMs when available; otherwise extract directly from the shared ZIP | Converted NIfTIs/JSON, FreeSurfer results, scripts and logs; temporary DICOM extraction only when needed |
| [4: QA and 3D printing](Module-4-MRI-QA-and-3D-Print-Prep) | Your existing Module3 subjects; shared software and containers | QC/3D-print results and one small set of T1 working copies for CAT12 |
| [5: GLM](Module-5-FreeSurfer-GLM) | Your Module3 subjects for statistics; shared tutorial archive | One extraction excluding unrelated exercises, model text files and results; reuse images across models |
| [6: FSL ANAT](Module-6-FSL-ANAT) | Your existing Module3 T1 image | One subject's FSL output directory and log |
| [7: CAT12 VBM](Module-7-CAT12-VBM) | Shared software and original class scans | Only the original T1 working scans and sidecars, one set of preprocessing results, batches and models |
| [8: Brain age](Module-8-Brain-Age) | Your existing Module3 FreeSurfer images; shared containers | Converted/cropped inputs, predictions, logs and one personal model cache |
| [9: CONN](Module-9-Resting-State-fMRI-with-CONN) | Shared software | One set of assigned raw working scans and one CONN project with its results |
| [10: Diffusion](Module-10-Diffusion-Imaging) | Read-only shared raw subjects and QSIPrep container | Small configuration and scripts, derivatives, and a separate temporary work directory per subject |

Some tools write beside their input images. For those exercises, private working inputs are intentional. Do not replace CAT12 or CONN working inputs with shortcuts unless the instructor has tested that exact workflow.

## Check your storage

In a HiPerGator Terminal, this shows your total and the size of each immediate subdirectory:

```bash
du -h --max-depth=1 "/blue/psb4353c/share/students/$USER" | sort -h
```

To look inside a large module, use that module's path instead. This is read-only. On a large file tree it can take several minutes and print nothing while it works; that is normal, so wait for the prompt to return. Run it when needed, not repeatedly.

```bash
blue_quota
orange_quota
```

These commands show allocation usage and quota information; check file-count limits as well as space. A filesystem can run out of its allowed number of files even when it has room for more bytes. See [UF file-system quotas](https://docs.rc.ufl.edu/domain/file_quotas/).

## Cleanup without losing your work

Do not delete files while a job is running. Keep assignment results, logs, scripts, metadata, and reports through grading, and keep Module3 data for the later modules that use them. A saved MATLAB, SPM, or CONN project often refers to image files elsewhere; saving the project file alone does not preserve those images.

After successful processing, the instructor can help identify redundant private archives, private DICOM extractions, and documented temporary work directories. Review their exact paths and confirm they are reproducible before deleting them. The module setup scripts do not delete existing student work.

Avoid broad cleanup commands such as deleting every `.nii`, `.gz`, or `tmp*` file. Filenames alone do not tell you whether a file is required. Do not make a full extra dataset copy before each new analysis; save a new script or model directory that refers to the existing inputs.
