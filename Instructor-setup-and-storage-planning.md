# Instructor setup and storage planning

This page is for the instructor and teaching assistants. Students: see [Managing course storage](Managing-course-storage) instead. These are setup tasks, not commands students should run against the shared data.

## Shared source and permissions

Keep `/orange/jjtanner/imagingClass` as the master if desired. The module examples use `/blue/psb4353c/share/data` for class access. Stage required datasets there once, or choose another shared source with RC staff and update the source paths consistently. Do not have each student stage the same master data from Orange independently. Count any shared Blue copy separately from the Orange master when planning the two allocations.

Ensure students have read/traverse access to shared inputs and software but cannot modify them, including through inherited ACLs or group permissions. Keep write access with the instructor or designated maintainers. Students need write access to their own workspace. Check this from a student account; a directory's name or a symbolic link does not enforce read-only access. Avoid changing an entire allocation's permissions recursively.

Keep shared inputs and software versions stable during the course. Shared-input jobs depend on those paths remaining available.

## Prepare and check each dataset

- **Module3:** For the greatest saving, extract `ADNI_T1w.zip` once to the shared Module3 directory, so the DICOM tree is at `Module3/ADNI_T1w`. Inspect the archive layout first, confirm a student can read it, and protect it from student writes. The student instructions fall back to private extraction if this shared tree is absent, so they also work before that preparation is complete.
- **Module7:** Confirm the master has `vbm/Con/sub-*/anat` and `vbm/Sz/sub-*/anat`, with 20 subjects in each group and one original `sub-*_T1w.nii` or `.nii.gz` per subject. The setup rejects ambiguous duplicate compressed/uncompressed images and copies no CAT results. Adjust the documented layout/count if the teaching dataset changes.
- **Module5:** Place `tutorial_data_glm.tar.gz` in `/blue/psb4353c/share/data/Module5/` and confirm students can read it. Verify that the assignment setup extracts the inputs and resolves the `fsaverage` link.
- **Module10:** Confirm the shared subjects and `derivatives/eddy_params.json` exist. The updated wiki script copies that small configuration to each student's `code` directory, reads the raw dataset through a read-only container mount, and isolates each subject's temporary work. Replace old sample scripts distributed through the class drive with the updated wiki version before the next class.
- **All modules:** Run the revised workflow as a test student with student permissions and the actual installed software. Verify outputs, grading requirements, and peak storage before rolling it out to 60 students. Shell/setup checks alone do not validate the neuroimaging pipelines.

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
