## FSL `fsl_anat` Assignment on HiPerGator

### Purpose
FSL is a widely used software suite for analyzing structural and functional MRI data. In this assignment, you will run **one** T1-weighted structural scan through the **`fsl_anat`** pipeline on **HiPerGator**, look at what it produced, and submit its log.

Current FSL documentation for this tool: https://fsl.fmrib.ox.ac.uk/fsl/docs/structural/fsl_anat.html

### What `fsl_anat` does

`fsl_anat` is one command that runs the FSL structural tools covered in class, in this order:

| Step | FSL tool | What it does |
| --- | --- | --- |
| 1 | `fslreorient2std` | Turns the image to the standard orientation |
| 2 | `robustfov` | Crops away the neck |
| 3 | FAST | Corrects uneven brightness across the image (bias field) |
| 4 | FLIRT, then FNIRT | Registers the image to the MNI template: first linear, then non-linear |
| 5 | FNIRT-based masking (BET is the alternative) | Removes the skull (brain extraction) |
| 6 | FAST | Segments tissue into CSF, gray matter and white matter |
| 7 | FIRST | Segments subcortical structures such as the hippocampus |

So one run gives you practice reading the output of BET-style brain extraction, FLIRT, FNIRT, FAST and FIRST.

---

### What you will do
1. **Choose one subject** from your **ADNI BIDS** dataset (Module 3).
2. Create a Module6 working directory.
3. Run `fsl_anat` on HiPerGator (either via **SBATCH** *or* a **HiPerGator Desktop session**). Do not run it on the login node. See [Getting a compute session](Getting-a-compute-session-on-HiPerGator).
4. Look at the outputs in FSLeyes.
5. Submit the pipeline **log file** (`log.txt`).

---

### Requirements
- **Input file:** your Module 3 T1-weighted NIfTI file for one subject (`.nii.gz`).
- **Compute request:**
  - **RAM:** 6 GB or more
  - **Time:** 3 hours. FSL's documentation gives 30 to 90 minutes as typical (the instructor's test of `sub-6303` took about 22 minutes); the extra time covers a slow start.
- **Output naming:** use your BIDS subject ID as the output name.

---

### Step 1: Create your working directory (once)

```bash
mkdir -p /blue/psb4353c/share/students/$USER/Module6
cd /blue/psb4353c/share/students/$USER/Module6
pwd
```

Use the T1 image already in your Module3 BIDS directory as input; there is no need to copy it into Module6. Because you run the command from Module6, `fsl_anat` writes its outputs there. See [Managing course storage](Managing-course-storage).

### Step 2: Run `fsl_anat` (once)

These lines use `sub-6303`. If you choose the other subject, change `6303` to `6367` in both lines.

```bash
module load fsl
fsl_anat -i /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/sub-6303/ses-01/anat/sub-6303_ses-01_T1w.nii.gz -o sub-6303
```

- `-i` is the full path to the input image. If your Module 3 data are somewhere else, change this path.
- `-o sub-6303` is the output name. FSL adds `.anat`, so the output folder is `sub-6303.anat`.
- Choose one subject and run the pipeline once. If `sub-6303.anat` already exists, read its `log.txt` before starting again.

### How to run it (choose one)
**Option A: SBATCH script**
- Create an SBATCH script that:
  - requests **6 GB RAM** and **3 hours**, with the class account and QOS
  - changes into your Module6 directory
  - loads the `fsl` module
  - runs the `fsl_anat` command above
- Your Module 2 `hello_job.sh` and your Module 3 script are the models to copy from.

**Option B: HiPerGator Desktop session**
- Start a Desktop session with **6 GB RAM** and **3 hours**
- Open a terminal
- Run the commands above

*You are expected to use the skills you have already practiced in this course to set up either option. This is deliberate: writing the script yourself is part of the assignment.*

---

### Step 3: Look at what it made

When the run has finished, list the output folder:

```bash
ls /blue/psb4353c/share/students/$USER/Module6/sub-6303.anat
```

![Screenshot of a terminal listing the sub-6303.anat folder: about forty files, among them log.txt, T1.nii.gz, T1_biascorr.nii.gz, T1_biascorr_brain.nii.gz, T1_biascorr_brain_mask.nii.gz, T1_fast_pve_0, 1 and 2, T1_fast_pveseg.nii.gz, T1_subcort_seg.nii.gz, T1_to_MNI_lin.nii.gz, T1_to_MNI_nonlin.nii.gz, T1_vols.txt and the folder first_results.](images/m6-anat-folder.jpg)

*A finished `sub-6303.anat` folder. (The listing was one wide block on screen; it is shown here in two halves, one above the other, so that the names stay readable.) If yours has far fewer files, or no `T1_subcort_seg.nii.gz`, the run stopped early: read the end of `log.txt`.*

The files that matter most (all `.nii.gz` unless noted):

| File in `sub-6303.anat` | What it is |
| --- | --- |
| `log.txt` | The record of every step. This is what you submit. |
| `T1_biascorr` | The image after bias-field correction |
| `T1_biascorr_brain`, `T1_biascorr_brain_mask` | The brain-extracted image and its mask |
| `T1_fast_pve_0`, `T1_fast_pve_1`, `T1_fast_pve_2` | How much of each voxel is CSF, gray matter and white matter |
| `T1_to_MNI_lin`, `T1_to_MNI_nonlin` | The image after linear and after non-linear registration to MNI space |
| `T1_subcort_seg`, `first_results/` | Subcortical structures found by FIRST |
| `T1_vols.txt` | A scaling factor and brain volumes used for head-size correction |

<!-- INSTRUCTOR: checked on 2026-12-24 with a real run of sub-6303 (FSL 6.0.7, about 22 minutes on 1 core). T1_vols.txt is not used for grading (decided 2026-12-24). -->

In a HiPerGator Desktop session, view the brain mask and the subcortical segmentation on top of the corrected image:

```bash
module load fsl
cd /blue/psb4353c/share/students/$USER/Module6/sub-6303.anat
fsleyes T1_biascorr T1_biascorr_brain_mask T1_subcort_seg &
```

FSLeyes takes up to a minute to open. At first the brain mask hides the brain, because it is a solid white layer on top of the image:

![Screenshot of FSLeyes just after opening the three images. Side, front and top views of the head are shown; the whole brain is covered by a solid white area, and a few gray shapes lie in the middle where the deep structures are. The Overlay list at the bottom left holds T1_subcort_seg, T1_biascorr_brain_mask and T1_biascorr. The Location panel at the bottom right gives the position of the green crosshair and the value of each image there.](images/m6-fsleyes-first-view.jpg)

*What you see first. Nothing is wrong: the white area is the brain mask, drawn at full strength over the T1 image.*

Each image you opened is an **overlay**, listed at the bottom left with the last one you named on top. To change how one is drawn, first click its name in the **Overlay list**, then use the controls in the bar at the top, which always act on the selected overlay:

1. Click `T1_biascorr_brain_mask` in the Overlay list.
2. Drag the **Opacity** slider (top, toward the left) to about a quarter. The brain shows through the mask.
3. Open the color-map menu (top, toward the right; it says **Greyscale**) and choose a color such as **Blue**.

   ![Screenshot of FSLeyes with the color-map menu open. The menu lists Greyscale, Red-Yellow, Blue-Light blue, Red, Blue, Green, Yellow, Pink, Hot, Cool, Copper, HSV, Freesurfer HSV, Render1, Render1t, Render2, Render2t, Render3, MGH Sub-cortical, MGH Cortical, Random, and a group of names ending in Brain colours. Behind the menu the brain is now visible through a gray see-through mask.](images/m6-fsleyes-colormap-menu.jpg)

   *The color-map menu, opened after the opacity of the mask was lowered (the brain now shows through).*

4. Click `T1_subcort_seg` in the Overlay list, open the color-map menu again and choose **MGH Sub-cortical**. Each deep structure gets its own color.

![Screenshot of FSLeyes after the changes. The brain is tinted see-through blue up to the inside of the skull, and the deep structures found by FIRST, including the thalamus, caudate, putamen, hippocampus and brainstem, are filled with different colors on both sides.](images/m6-fsleyes-overlays.jpg)

*The result. The blue tint is the brain mask: check that it covers the brain and stops at the skull. The colored shapes are the subcortical segmentation: check that each lies on the structure it is meant to be, on both sides. Click anywhere in a view to move the crosshair there, and use the **Zoom** slider in the toolbar to enlarge the views. The eye button beside an overlay's name hides or shows it.*

### Check your understanding

1. With the brain mask overlaid on `T1_biascorr`: did brain extraction remove any cortex, or leave any skull or membrane? Where?
2. Open `T1_to_MNI_lin` and `T1_to_MNI_nonlin` in turn over the MNI template (`$FSLDIR/data/standard/MNI152_T1_2mm`). Where does the non-linear step help most in an older adult's brain?
3. Get the hippocampus volumes from FIRST with the two commands below. The **second** number each prints is the volume in cubic millimeters. Compare the left value with the left hippocampus in your Module 5 FreeSurfer table. **Bring both numbers to class in week 7.**

```bash
fslstats T1_subcort_seg -l 16.5 -u 17.5 -V    # left hippocampus (label 17)
fslstats T1_subcort_seg -l 52.5 -u 53.5 -V    # right hippocampus (label 53)
```

---

### What to submit
Upload **the `log.txt` file** produced by your run.

It is at the top level of your output folder: `/blue/psb4353c/share/students/$USER/Module6/sub-6303.anat/log.txt` (with your own subject ID).

**Understanding check (part of this assignment).** Also complete the **Module 6 understanding check** in Canvas by the same due date. It has five multiple-choice questions on the main ideas of this page and two short answers about your own results, so do it after `fsl_anat` has finished. Keep this page open while you answer, along with FSLeyes, the two `fslstats` results and your Module 5 FreeSurfer table. The "Check your understanding" questions on this page are practice for it.
