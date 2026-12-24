# Instructor setup and storage planning

This page is for the instructor and teaching assistants. Students: see [Managing course storage](Managing-course-storage) instead. These are setup tasks, not commands students should run against the shared data.

## Shared source and permissions

Keep `/orange/jjtanner/imagingClass` as the master if desired. The module examples use `/blue/psb4353c/share/data` for class access. Stage required datasets there once, or choose another shared source with RC staff and update the source paths consistently. Do not have each student stage the same master data from Orange independently. Count any shared Blue copy separately from the Orange master when planning the two allocations.

Ensure students have read/traverse access to shared inputs and software but cannot modify them, including through inherited ACLs or group permissions. Keep write access with the instructor or designated maintainers. Students need write access to their own workspace. Check this from a student account; a directory's name or a symbolic link does not enforce read-only access. Avoid changing an entire allocation's permissions recursively.

Keep shared inputs and software versions stable during the course. Shared-input jobs depend on those paths remaining available.

## Prepare and check each dataset

- **Module3:** For the greatest saving, extract `ADNI_T1w.zip` once to the shared Module3 directory. The archive unpacks to a folder named `ADNI_T1_dicom`, so the DICOM tree is at `Module3/ADNI_T1_dicom`, which is the name the student instructions look for. Confirm a student can read it, and protect it from student writes. The student instructions fall back to private extraction if this shared tree is absent, so they also work before that preparation is complete.
- **Module4:** The quality-check part uses `neurotools/fsqc.sif`. The 3D-print part uses `neurotools/3dprintprep-2.0.0.sif`, which reads a finished FreeSurfer subject directly and no longer needs FSQC, FreeSurfer or a license. Build it once in the `neurotools` folder with `apptainer build 3dprintprep-2.0.0.sif docker://jjtanner/3dprintprep:2.0.0`, then run the job script from the Module 4 page on one class subject before class. The older `3dprintprep_latest.sif` (version 1.0.1, which needed FSQC surface files) is no longer used. Each brain leaves about 140 MB of component surfaces in the student's `3dprint` folder plus a final STL of about 35 MB; only the STL is needed after grading. The job asks for 2 cores, 4 GB and 15 minutes; a test export of one class subject took 12 seconds and 1.1 GB.
- **Module7:** Confirm the master has `vbm/Con/sub-*/anat` and `vbm/Sz/sub-*/anat`, with 20 subjects in each group and one original `sub-*_T1w.nii` or `.nii.gz` per subject. The setup rejects ambiguous duplicate compressed/uncompressed images and copies no CAT results. Adjust the documented layout/count if the teaching dataset changes.
- **Module5:** Place `tutorial_data_glm.tar.gz` in `/blue/psb4353c/share/data/Module5/` and confirm students can read it. Verify that the assignment setup extracts the inputs and resolves the `fsaverage` link.
- **Module10:** The page uses `neurotools/qsiprep-26.3.0.sif` (build it in a job with 32 GB of memory: `apptainer build --mksquashfs-args "-processors 4 -mem 8G" qsiprep-26.3.0.sif docker://pennlinc/qsiprep:26.3.0`; without those limits the compression step can run out of memory) and two participants, `sub-CON03` and `sub-CON04`, from the public BTC_preop dataset (OpenNeuro ds001226, CC0). Confirm that `Module10` holds both subjects (each with `ses-preop/anat` and `ses-preop/dwi`, the latter with an `acq-AP` scan and a two-volume `acq-PA` scan), `dataset_description.json`, and `derivatives/eddy_params.json`; QSIPrep 26.3.0 rejects an eddy settings file unless `"cnr_maps"` is `true`. The earlier class scans (`sub-004`, `sub-005`) cannot be used with this version: its FSL eddy step accepts at most 7 b-value shells and those scans have 11. To check any replacement data before a run, use QSIPrep's planning tool, for example `apptainer exec --containall -B /path/to/Module10:/in:ro qsiprep-26.3.0.sif qsiplan /in --participant-label CON03 --hmc-method eddy`; an `ERROR` line means a real run would stop. Scripts written for QSIPrep 1.1.1 do not work with 26.3.0 (`--fs-license-file` and `--output-resolution` are gone), so remove old sample scripts from the class drive. A test of `sub-CON03` without a GPU finished with no errors in about 2 hours 10 minutes on 8 cores and 32 GB. The page's GPU version has not been run: run one subject as a test student before class and set the job's time, memory and cores from what it used. The current request (10 cores, 64 GB, one GPU, 3 hours) was set for the earlier, larger scans. The results for `sub-CON03` take about 0.5 GB, not counting the work folder.
- **Module9:** Confirm `Module9/rsfMRI_dataset.zip` is readable. It unpacks to `rsfMRI_Class` with 14 subjects (7 `sub-CON`, 7 `sub-PAT`), each with one T1-weighted and one resting-state image under `ses-preop`, and a `participants.tsv` that holds the covariates. Each student extracts a private copy because CONN writes beside the images. This is the largest per-student module: expect about 42 GB per student, or about 2 TB for 49 students. That figure is scaled from a complete test run (20 subjects, 87 GB, peak memory 8 GB) and has not been measured with 14. Remove the Schaefer atlas (`schaefer.*`) from `neurotools/conn/rois` in the class copy of CONN and check that it stays out after any CONN update: CONN 25.b loads every atlas in that folder by default and saves one map per region per subject, so those 400 regions would add about 19 GB per student. Leave `networks` and `atlas` in place.
- **Registration:** The notebook needs the class Python environment at `neurotools/envs/psb4353c`, the template folder `neurotools/templateflow`, and `registration/ds001233` and `registration/figures`. Open the notebook once as a test student and run every cell: its file paths and its kernel name must match the current class allocation.
- **All modules:** Run the revised workflow as a test student with student permissions and the actual installed software. Verify outputs, grading requirements, and peak storage before rolling it out to 60 students. Shell/setup checks alone do not validate the neuroimaging pipelines.

## Written instructions, videos and pictures

Since December 2026 every module page is meant to be complete without any video. The videos are kept only in an "Optional videos" list at the end of each page. Background that used to be given only in a video (what a GLM is, how VBM differs from FreeSurfer, what diffusion MRI measures) is now written on the page.

On 2026-12-24 the names of windows, tabs and buttons were checked in the software itself, in a MATLAB R2024b session on HiPerGator (CONN 25.b, SPM12, Freeview 7.4.1), and the screenshots in Modules 4, 5, 7 and 9 were taken there. They show your own account's data: the finished 20-subject CONN test project, the class Module 4 subject `sub-6303` (ADNI), the FreeSurfer tutorial group analysis, and the class Module 7 folder. Still to confirm, because doing them would have changed the test project or needed results that were not at hand:

- **Module 9:** creating a new project; **Find** and **Import** in the file panel (Find listed nothing in the one test made); the questions asked after **Start** (students answer 14 for the number of parallel jobs); the QA plots window; switching to ROI-to-ROI in the results tab. Students keep CONN's default analyses, Voxel-to-Voxel included.
- **Module 7:** the SPM results display with the **whole brain** table, and the Basic Models and Get TIV batches; no finished VBM analysis was opened.

Later the same day a second round was made in a HiPerGator Desktop session (2 cores, 24 GB) and in the Open OnDemand shell and Files pages, for the pages that had no screenshots. Everything was run on copies or read-only links in a test folder, `/blue/jjtanner/wiki_shots`, using the archive in `/orange/jjtanner/imagingClass`:

| Page | What was run or opened | Result |
| --- | --- | --- |
| Getting a compute session, Module 2 | The Clusters menu, the shell, the Desktop form and session card, the Applications menu; `pwd`, `ls`, `cat`; a 5-minute `hello` job under account `jjtanner` | All as written. Menu spellings corrected to the real ones (**HiperGator Shell Access**, **Hipergator Desktop**, **Matlab**, **Jupyter Notebook**). |
| Module 3 | The DICOM conversion block on the class DICOMs; the end of the archived `recon-all.log` | Conversion took 17 seconds and gave the two expected images. `recon-all` itself was not run. |
| Module 4 | FSQC with the class container on both subjects; the SPM Toolbox menu, the cat12 window and the Segment batch in MATLAB R2024b; CAT12 segmentation of both T1 images, started but not seen to finish | FSQC took about 2 minutes. CAT12 was 24 minutes into its run, on the surfaces of both brains, when the browser's Open OnDemand sign-in ended, so its reports were not seen. Two corrections: an `.html` file opened from the Open OnDemand Files view is shown as code, so the page now says to open the `.png` pictures there or download the folder; and the atlas setting is named **hammers (free academic use)** under **Process Volume ROIs**. |
| Module 6 | `fsl_anat` on `sub-6303`, then FSLeyes | 22 minutes. The scaling factor in `T1_vols.txt` came out at 0.38 for this scan, which is unusually low; that file is not used for grading. |
| Module 8 | All five steps on both subjects | Ran as written in about 5 minutes. `predictions.csv` has the header `,age,prediction`. The TensorFlow GPU messages are harmless and are now explained on the page. |
| Module 10 | The two raw diffusion scans of `sub-CON03` in FSLeyes | Pictures of a b = 0 volume, a b = 2800 volume, and the AP and PA b = 0 volumes. QSIPrep was not run, so there is no picture of its report. |

Things noticed along the way that are yours to decide:

- **ParaView from a terminal failed** in your account with `failed to retrieve information for /home/jjtanner/.singularity ... no such file or directory`. Module 4 tells students to open the STL in ParaView on HiPerGator; it is worth trying that from a student-like account, or pointing students to the Paraview entry under Interactive Apps.
- **`module load matlab` with no version loads R2026a.** The pages tell students to choose R2024b in the MATLAB app, which is where it matters. In a terminal, `module load matlab/2024b` is needed, and loading MATLAB unloads FreeSurfer in that terminal.
- **MATLAB started from a terminal with its output sent to a file exits as soon as its start-up command finishes** unless `-desktop` is given. This does not affect students, who use the MATLAB app.
- **Results that students hand in are not shown on the wiki** (confirmed 2026-12-24). The predicted ages (Module 8) and the numbers in `T1_vols.txt` (Module 6) were cropped out of the pictures; they are recorded in the course review notes. The same applies to the quality ratings in a CAT12 report.

Still not captured: the JupyterLab pages (Alternative Module 2 and the registration example), which would have needed a new Jupyter session; the CAT12 report; the QSIPrep report; the SPM results for Module 7; and the STL in a viewer.

Pictures are stored in the wiki's `images` folder and linked from a page as `![description](images/NAME.jpg)`. Three of them (in Modules 5 and 10) are concept diagrams, not screenshots; one (`m10-ap-pa-b0.jpg`) is four real FSLeyes views placed side by side with a label added above each pair.

## Copies that share storage

Where the setup uses `cp --reflink=auto`, it requests independent copies that share unchanged storage blocks if supported. Otherwise, GNU `cp` makes ordinary copies. Do not budget on reflink savings without RC confirmation for the actual source/destination filesystems and quota accounting. Copies from Orange to Blue should be budgeted as full copies unless RC confirms otherwise.

Do not use `cp -al` or other hard-link methods for writable student datasets: those names refer to the same file, so an edit can change the original. Symbolic links are shortcuts to the original, not independent writable copies. The default student workflows do not require either approach. See [GNU copy options](https://www.gnu.org/software/coreutils/manual/html_node/cp-invocation.html).

## Budget for outputs and temporary work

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
