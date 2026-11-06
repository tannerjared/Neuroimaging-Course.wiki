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
        ├── Module7/
        ├── Module9/
        └── Module10/
```

If you have already been using `/blue/psb4353c/$USER` or another instructor-approved directory, keep using it and update the example paths. Do not create a second copy just to match a tutorial. In a Bash Terminal, `$USER` expands to your Gatorlink ID. In a GUI path field, type your actual ID.

1. Run `pwd` and check where you are before copying, extracting, or running a script.
2. Set up only the module you are starting. Do not copy the entire `imagingClass` directory or all `Module*` directories.
3. Run a module's setup once. If a setup block says the destination already exists, inspect and reuse it. Do not rename it to `old`, `backup`, or `copy` just to rerun setup.
4. If setup was interrupted, ask for help with that existing folder. A partially created folder is not proof that setup finished.
5. Open an existing project when continuing work. Before resubmitting a job, check its log and `squeue -u "$USER"`.
6. Copy small scripts and design files when you need to edit them. Use shared containers and software from their existing locations.

Older videos may show whole-folder copying or different paths. Follow the current written setup instructions on the module page.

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

To look inside a large module, use that module's path instead. This is read-only, although a large file tree can take time to scan. Run it when needed, not repeatedly in a tight loop.

```bash
blue_quota
orange_quota
```

These commands show allocation usage and quota information; check file-count limits as well as space. A filesystem can run out of its allowed number of files even when it has room for more bytes. See [UF file-system quotas](https://docs.rc.ufl.edu/domain/file_quotas/).

## Cleanup without losing your work

Do not delete files while a job is running. Keep assignment results, logs, scripts, metadata, and reports through grading, and keep Module3 data for the later modules that use them. A saved MATLAB, SPM, or CONN project often refers to image files elsewhere; saving the project file alone does not preserve those images.

After successful processing, the instructor can help identify redundant private archives, private DICOM extractions, and documented temporary work directories. Review their exact paths and confirm they are reproducible before deleting them. The module setup scripts do not delete existing student work.

Avoid broad cleanup commands such as deleting every `.nii`, `.gz`, or `tmp*` file. Filenames alone do not tell you whether a file is required. Do not make a full extra dataset copy before each new analysis; save a new script or model directory that refers to the existing inputs.

## Instructor setup and storage planning

These are setup tasks for the instructor, not commands students should run against the shared data.

### Shared source and permissions

Keep `/orange/jjtanner/imagingClass` as the master if desired. The module examples use `/blue/psb4353c/share/data` for class access. Stage required datasets there once, or choose another shared source with RC staff and update the source paths consistently. Do not have each student stage the same master data from Orange independently. Count any shared Blue copy separately from the Orange master when planning the two allocations.

Ensure students have read/traverse access to shared inputs and software but cannot modify them, including through inherited ACLs or group permissions. Keep write access with the instructor or designated maintainers. Students need write access to their own workspace. Check this from a student account; a directory's name or a symbolic link does not enforce read-only access. Avoid changing an entire allocation's permissions recursively.

Keep shared inputs and software versions stable during the course. Shared-input jobs depend on those paths remaining available.

### Prepare and check each dataset

- **Module3:** For the greatest saving, extract `ADNI_T1w.zip` once to the shared Module3 directory, so the DICOM tree is at `Module3/ADNI_T1w`. Inspect the archive layout first, confirm a student can read it, and protect it from student writes. The student instructions fall back to private extraction if this shared tree is absent, so they also work before that preparation is complete.
- **Module7:** Confirm the master has `vbm/Con/sub-*/anat` and `vbm/Sz/sub-*/anat`, with 20 subjects in each group and one original `sub-*_T1w.nii` or `.nii.gz` per subject. The setup rejects ambiguous duplicate compressed/uncompressed images and copies no CAT results. Adjust the documented layout/count if the teaching dataset changes.
- **Module5:** Use the compact `tutorial_data_glm.tar.gz` archive (about 31 MB). It already excludes unrelated exercises and preprocessing inputs. Extract it once without exclusion options, keep its folder layout and `fsaverage` link intact, and reuse the prepared left-hemisphere thickness data for both models. Export aseg/aparc statistics from your existing Module3 reconstructions.
- **Module10:** Confirm the shared subjects and `derivatives/eddy_params.json` exist. The updated wiki script copies that small configuration to each student's `code` directory, reads the raw dataset through a read-only container mount, and isolates each subject's temporary work. Replace old sample scripts distributed through the class drive with the updated wiki version before the next class.
- **All modules:** Run the revised workflow as a test student with student permissions and the actual installed software. Verify outputs, grading requirements, and peak storage before rolling it out to 60 students. Shell/setup checks alone do not validate the neuroimaging pipelines.

### Copies that share storage

Where the setup uses `cp --reflink=auto`, it requests independent copies that share unchanged storage blocks if supported. Otherwise, GNU `cp` makes ordinary copies. Do not budget on reflink savings without RC confirmation for the actual source/destination filesystems and quota accounting. Copies from Orange to Blue should be budgeted as full copies unless RC confirms otherwise.

Do not use `cp -al` or other hard-link methods for writable student datasets: those names refer to the same file, so an edit can change the original. Symbolic links are shortcuts to the original, not independent writable copies. The default student workflows do not require either approach. See [GNU copy options](https://www.gnu.org/software/coreutils/manual/html_node/cp-invocation.html).

### Budget for outputs and temporary work

Measure the master and module sizes on HiPerGator:

```bash
du -h --max-depth=1 /orange/jjtanner/imagingClass | sort -h
```

For 60 students, use:

```text
Full-copy approach:
shared master + 60 × (copied inputs + retained outputs + peak temporary work)

Shared-input approach:
shared inputs + 60 × (necessary private inputs + retained outputs + peak temporary work)
```

Do this separately for each filesystem/allocation. Measure one complete test student's work; starter data alone underestimates preprocessing storage. Add an explicit allowance for failed jobs, reruns, and accidental copies (for example, compare a 25% and 50% allowance). These are planning scenarios, not measured predictions. If earlier modules are retained, include them alongside the current module's peak work.

`du` normally does not follow symbolic links and may overcount physical space shared by reflinks. Quota reports and RC staff are the final reference for how the allocation is charged. Periodically review the largest student/module directories and address unexpected growth with the student; do not automatically delete or deduplicate their files.
