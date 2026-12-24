# Module 7: CAT12 VBM

## What is a VBM analysis?

Voxel-based morphometry (VBM) tests, at every voxel in the brain, whether the amount of gray matter differs between groups or goes with some measure such as age or a test score. (White matter can be analyzed the same way but usually isn't.)

**Volume or "density"?** You will see both words in papers. Here is what they refer to:

- After CAT12 segments a scan, each voxel of the gray matter map holds the fraction of that voxel that is gray matter, a number from 0 to 1.
- To compare people, every brain is warped to match a template. Warping stretches some regions and shrinks others.
- If nothing is done about that, the warped values describe the *concentration* (often called density) of gray matter: how much of the tissue in a region is gray matter, regardless of how big the region was.
- CAT12 by default writes **modulated** maps, the files whose names start with `mwp1`. Modulation multiplies each voxel by how much it was stretched or shrunk, so the values once again reflect the actual **volume** of gray matter in that region.

So in this module we are analyzing gray matter **volume**. Because modulated values still reflect how big each person's head is overall, we add total intracranial volume (TIV) to the statistical model. There is ongoing discussion of the best way to account for head size: [https://link.springer.com/article/10.1007/s11682-016-9656-9](https://link.springer.com/article/10.1007/s11682-016-9656-9)

## How VBM differs from what you did with FreeSurfer

In Modules 3 to 5 you measured the brain with FreeSurfer. VBM asks a similar question in a different way. Both are widely used, and they often point to the same regions, but they are not interchangeable.

| | FreeSurfer (surface-based) | VBM with CAT12 (voxel-based) |
| --- | --- | --- |
| What is measured | Cortical thickness, surface area and curvature at each point on the cortical surface; volumes of labeled structures | The amount of gray matter at each voxel of the image |
| How brains are lined up | Each person's cortical surface is matched to an average surface by its folding pattern | Each person's whole image is warped to a template in MNI space |
| Unit of the statistics | A vertex on the surface (about 160,000 per hemisphere), or a region | A voxel (several hundred thousand in the brain) |
| What is covered | The cortex in detail; deep structures only as one volume each | The whole brain, including deep gray matter and the cerebellum |
| Computer time for one brain | Many hours | Around an hour |
| How results are shown | Colored patches on an inflated surface | Clusters on slices or a "glass brain" |

Two things follow. First, a VBM difference in the cortex does not say *why* there is less gray matter: thinner cortex, smaller surface area, a different folding pattern and small errors in lining up the brains can all produce it. FreeSurfer measures thickness and area separately. Second, VBM tests the deep structures and cerebellum voxel by voxel, which the surface analysis in Module 5 did not.

If you're interested in learning more about VBM, this review explains the modulated and unmodulated approaches in detail (Mechelli, Price, Friston and Ashburner, 2005): [https://www.fil.ion.ucl.ac.uk/spm/doc/papers/am_vbmreview.pdf](https://www.fil.ion.ucl.ac.uk/spm/doc/papers/am_vbmreview.pdf)

## Plan your time

- **Preprocessing takes about 6 hours or more** of computer time for the 40 scans. You do not need to be present; start it and come back.
- Everything after preprocessing is relatively quick.
- The most demanding parts conceptually are setting up the statistical model and reading the results.
- You do not need to do a separate quality assessment for this assignment. T1-weighted images are provided, already organized into one folder per group (`Con` for controls and `Sz` for patients).

Data are stored in `/blue/psb4353c/share/data/Module7/vbm`. Use **Step 1 below once** to make a working copy of only the original T1 scans in `Module7/vbm`. Do not copy the full Module7 directory or repeat the setup. If you already started in a different folder, keep that location rather than creating a second copy.

My tutorial is mostly based on one created by Dr. Jahn. We are using different data, but his guide is a great resource if anything here is unclear:

- Preprocessing: [https://andysbrainbook.readthedocs.io/en/latest/CAT12/CAT12_03_Preprocessing.html](https://andysbrainbook.readthedocs.io/en/latest/CAT12/CAT12_03_Preprocessing.html)
- Group analysis: [https://andysbrainbook.readthedocs.io/en/latest/CAT12/CAT12_04_Analysis.html](https://andysbrainbook.readthedocs.io/en/latest/CAT12/CAT12_04_Analysis.html)

**Everything you need is written on this page.** The optional videos are listed at the end.

# Tutorial: Running a VBM Analysis with CAT12, SPM12, and MATLAB

This tutorial explains how to run a **voxel-based morphometry (VBM)** analysis on structural MRI data using **CAT12**, **SPM12**, and **MATLAB**.

## What VBM does

Voxel-based morphometry (VBM) is a method for testing whether local gray matter volume or concentration differs across the brain. In a typical study, you start with T1-weighted structural MRI scans, preprocess them, and then test for voxelwise differences between groups.

In this module, the goal is to compare **two groups**:

- controls
- people with schizophrenia

The same general workflow also applies to many other two-group studies.

---

## Overview of the workflow

You will complete the analysis in this order:

1. Stage only the original T1 scans in **your own writable directory**, once.
2. Launch **MATLAB** on HiPerGator.
3. Add **SPM12** to the MATLAB path.
4. Open **CAT12** through SPM.
5. Run **segmentation/preprocessing** on all structural scans.
6. Confirm which subjects finished successfully.
7. Reprocess any subjects that failed.
8. Smooth the gray matter images.
9. Extract **total intracranial volume (TIV)**.
10. Set up the **second-level statistical model**.
11. Add **model estimation** and **contrasts** to the batch.
12. Run the batch.
13. Review the results carefully.

---

## Before you start

You should already have:

- access to HiPerGator
- access to MATLAB through an interactive session
- access to an SPM12 installation that includes CAT12
- a folder containing structural MRI files in `.nii` or `.nii.gz` format
- two subject groups organized into separate folders

This tutorial assumes your data are already arranged in two folders, one per group, and that each subject has a structural scan inside that folder structure.

---

## Step 1: Set up one writable copy of the original scans

CAT12/SPM needs a writable workspace for this exercise. We will copy **only the original T1 images and their JSON sidecars**, keeping the `Con` and `Sz` subject folders. We will not copy anyone else's preprocessing results, `2ndLevel` analyses, archives, or software. Do not use hard links or symbolic links for these working images.

Run the following block once in a HiPerGator Terminal. It checks the layout used in this tutorial: 20 subjects in each group, with one original T1 image per subject in `anat`. If your dataset has a different layout or contains both `.nii` and `.nii.gz` versions of one scan, it stops before copying; ask the instructor which files to use.

If your Module7 folder already exists, the block also stops. Keep using it if setup is complete. For an interrupted copy, inspect the existing folder with the instructor instead of rerunning into another directory.

```bash
bash <<'BASH'
set -euo pipefail
shopt -s nullglob
source_dir=/blue/psb4353c/share/data/Module7/vbm
base=/blue/psb4353c/share/students/$USER/Module7

if [ -e "$base" ] || [ -L "$base" ]; then
    echo "STOP: $base already exists. Inspect and reuse it."
    exit 1
fi
inputs=()
for group in Con Sz; do
    subjects=("$source_dir/$group"/sub-*/)
    if [ "${#subjects[@]}" -ne 20 ]; then
        echo "STOP: Expected 20 subject folders in $group; found ${#subjects[@]}."
        exit 1
    fi
    for subject in "${subjects[@]}"; do
        scans=("${subject}"anat/sub-*_T1w.nii "${subject}"anat/sub-*_T1w.nii.gz)
        if [ "${#scans[@]}" -ne 1 ] || [ ! -r "${scans[0]}" ]; then
            echo "STOP: Expected one readable original T1 scan in ${subject}anat."
            exit 1
        fi
        inputs+=("${scans[0]}")
    done
done

mkdir -p "$(dirname "$base")"
mkdir "$base"
mkdir "$base/vbm"
for source in "${inputs[@]}"; do
    relative=${source#"$source_dir/"}
    dest="$base/vbm/$relative"
    mkdir -p "$(dirname "$dest")"
    if [[ "$source" == *.nii.gz ]]; then
        # Write one uncompressed working image; keep the compressed master shared.
        gzip -dc "$source" > "${dest%.gz}"
        stem=${source%.nii.gz}
        dest_stem=${dest%.nii.gz}
    else
        cp --reflink=auto "$source" "$dest"
        chmod u+rw "$dest"
        stem=${source%.nii}
        dest_stem=${dest%.nii}
    fi
    if [ -f "$stem.json" ]; then
        cp --reflink=auto "$stem.json" "$dest_stem.json"
        chmod u+rw "$dest_stem.json"
    fi
done
printf 'Staged %s original scans in %s/vbm\n' "${#inputs[@]}" "$base"
du -sh "$base/vbm"
BASH
```

`--reflink=auto` uses storage-sharing copies if the filesystem supports them; otherwise it makes ordinary independent copies. We cannot assume this saves space on HiPerGator. The main saving here is limiting what we copy. Compressed originals are expanded directly into a single `.nii` working file for SPM, without retaining a second private `.nii.gz` copy.

In MATLAB, set your working directory with:

```matlab
cd(fullfile('/blue/psb4353c/share/students', getenv('USER'), 'Module7', 'vbm'))
```

MATLAB does not expand `$USER` when you paste it into a path field. Use your actual Gatorlink ID there, or the command above. Keep using the same directory for preprocessing, smoothing, and group analysis. See [Managing course storage](Managing-course-storage).

---

## Step 2: Launch MATLAB on HiPerGator

Launch MATLAB through an interactive session.

**MATLAB 2025b appeared unstable** for this workflow when it was tried, so use **MATLAB R2024b**, the same version as in Module 4.

In Open OnDemand (`ood.rc.ufl.edu`), open **Interactive Apps** and choose **MATLAB**. In the form, enter the settings below. The QoS is typed into the QoS field, and the cluster partition should be left at "default".

Suggested settings:

- MATLAB version: **2024b**
- cores: **8**
- memory: **32 GB RAM**
- time: **24 hours**
- account: **psb4353c**
- QoS: **psb4353c-b**

Preprocessing often takes several hours. A full run may take **6 hours or more**, depending on the data and system load.

---

## Step 3: Check if SPM12 is in the MATLAB path

Once MATLAB opens, tell it where **SPM12** is. In the MATLAB command window, type:

```matlab
addpath('/blue/psb4353c/share/data/neurotools/spm12')
spm
```

If SPM opens without an error, the path is working. Continue with Step 4.

If spm does not open, add it to the path as described below.

### What to do if spm is not on the path

1. In MATLAB, open **Set Path**.
2. Add the folder containing **SPM12**.
3. Save the path.

Example SPM12 location:

```text
/blue/psb4353c/share/data/neurotools/spm12
```

### Common issue: MATLAB cannot save the default path

A common problem is that MATLAB cannot save changes to the default path because the installation directory is protected.

If that happens:

1. choose to save the path somewhere else
2. save it to a writable location
3. use your **home directory** unless you have another personal directory you prefer

Do **not** save your path settings into a shared class or lab directory unless that directory belongs to you.

### Quick test

In the MATLAB command window, type:

```matlab
spm
```

If SPM opens without an error, the path is working.

---

## Step 4: Open CAT12 through SPM

After SPM opens:

1. in the **SPM12: Menu** window, click the **Toolbox:** dropdown menu (lower left). If the list does not open on the first click, click again;
2. choose **cat12**, the last entry in the list.

![Screenshot of the SPM12 Menu window, titled SPM12 (7771): Menu and labeled SPM for PET and VBM. The upper part has buttons such as Realign, Coregister, Normalise, Smooth, Segment, Basic models, Review, Estimate, Bayesian and Results. In the lower part the Toolbox menu is open and lists DAiSS, DEM, FieldMap, MEEGtools and cat12.](images/m4-spm-toolbox-menu.jpg)

*The Toolbox menu in the SPM12 Menu window. Two buttons you will use later in this module are in this same window: **Smooth** (Step 9) and **Results** (Step 13).*

The **cat12** window opens. A help page and a poster also open in two other windows; you can ignore or close those.

![Screenshot of the cat12 window, headed Computational Anatomy Toolbox. Under Preprocessing are the buttons Segment, Segment Longitudinal, Volume Tools, ROI Tools, Surface Tools, Surface Calculator, Resamp. and Smooth Surf. and Display Surfaces. Under Statistical Analysis are Data Quality, TFCE, Basic Models, Estimate (Surface) Models, ROI Analysis and Get TIV. Under Result Presentation are Transf. SPM Maps and View Results. Under Tools are Help, Updates/Add-Ons, Quick Start Guide and Switch to Expert Mode.](images/m4-cat12-window.jpg)

*The cat12 window (CAT12.9). **Segment** (Step 5) is at the top left; **Get TIV** (Step 10) and **Basic Models** (Step 11) are under Statistical Analysis.*

If CAT12 does not appear, one of two things is usually wrong:

- you added the wrong SPM12 folder
- that SPM installation does not include CAT12

Fix that before moving on.

---

## Step 5: Run segmentation on all structural scans

This is the main preprocessing step for the VBM analysis. **Make sure you are in your directory within the MATLAB main window.** For example, if your data are in `/blue/psb4353c/share/students/$USER/Module7/vbm`, you should have that path in the MATLAB navigation bar near the top of the MATLAB window (not in SPM or CAT12). This will reduce the potential for permissions errors.

### Open the segmentation module

In CAT12:

1. Click **Segment**. The Batch Editor window opens, listing the settings for this step.
2. Click the **Volumes** line (it is marked `<-X`, meaning "nothing chosen yet"), then click the **Specify...** button below the list of settings. The SPM file selector opens. You will use this same window several times in this module.
3. Navigate to **your copied VBM folder**, not the shared original: in the folder list at the left, click a folder name to move into it, or type the path in the **Dir** box at the top and press Enter.
4. Stop at the top-level folder that contains **both groups** (`Con` and `Sz`).
5. In the **Filter** box, replace what is there with `^sub-.*_T1w\.nii$` and press Enter. This filter matches the original scans and not the images CAT12 will generate.
6. Click **Rec** (when the window is small the button shows only `R...`; it is the third small button under the folder list, after `?` and `Ed`). This is the recursive selection: SPM searches every folder below the one you are in and puts every matching file in the list of selected files at the bottom. The line above that list reports the count, for example `Selected 40/[1-...] files`.

![Screenshot of the SPM file selector. At the top are the Dir, Up and Prev boxes showing the current folder. Below them, the list at the left holds the folders Con and Sz and the list at the right is for files. Under the lists are the small buttons question mark, Ed and R (Rec), the Done button, and the Filter box holding the filter typed in step 5. A line reports how many files are selected, and the selected files are listed at the bottom.](images/m7-spm-file-selector.png)

*Taken in the shared class folder, where the scans are still compressed, so Rec found no files there ("Added 0/0 files"). In your own copy it finds 40.*

How to read the filter: `^` means "the name starts with", `.*` means "anything", `\.` is a real period, and `$` means "the name ends here". So `^sub-.*_T1w\.nii$` is "starts with `sub-`, ends with `_T1w.nii`".

### What you should see

In the example dataset, CAT12 should find **40 files total**:

- **20 controls**
- **20 individuals with schizophrenia**

The control scans appear first because the folders are arranged so the control group comes first alphabetically. Keeping that order consistent is helpful later when you define the group model.

If CAT12 does **not** find the expected number of files, stop and fix the problem before continuing. Usually this means one of the following:

- some files did not copy
- you selected the wrong folder
- the file filter is wrong
- recursive selection was not used

### Run preprocessing

After all expected files are selected:

1. Click **Done** in the file selector. You are back in the Batch Editor, and **Volumes** now shows 40 files.
2. Confirm that **Split job into separate processes** shows the number of cores you requested (8). To change a setting, click it once and then click the **Specify...** button below the list.
3. Scroll down the list of settings to **Writing options** and set **Surface and thickness estimation** to **No** for this volume-based assignment (it starts as **Yes**); we do not use cortical surfaces here.

   ![Screenshot of the Batch Editor for CAT12 segmentation. The Module List at the left holds CAT12: Segmentation. The settings at the right begin with Volumes, 2 files, and Split job into separate processes, 2, followed by Options for initial SPM12 preprocessing and Extended options for CAT12 preprocessing. Under Current Item: Volumes the selected file paths are listed. Below is the Specify button and a help box. In the toolbar the Run arrow is green.](images/m4-cat12-batch.jpg)

   *The Batch Editor with files chosen, taken from the two-brain run of Module 4 (2 files, 2 processes); yours shows 40 files and 8 processes. **Writing options** is farther down the same list. The Run arrow in the toolbar turns green once every required setting is filled in.*
4. Leave everything else at its default. The defaults already write what you need: the modulated normalized gray matter maps (`mwp1*`), the reports, and the XML information used for TIV and quality checks.
5. Save your batch so that you have a record of the settings: in the Batch Editor choose **File**, then **Save Batch**, and save it in your Module7 directory as `segment_batch.mat`.
6. Click the green **Run** arrow at the top of the Batch Editor.

CAT12 will then process each subject. The [CAT documentation](https://neuro-jena.github.io/cat12-help/) describes surface estimation as an additional analysis; it is not needed for this VBM exercise. If you already completed preprocessing with surfaces enabled, reuse those results rather than processing again just to change this setting.

---

## Step 6: Wait for preprocessing to finish

CAT12 preprocessing takes time. Do not assume it is finished just because MATLAB is still open.

### How to monitor progress

CAT12 runs several subjects at once, each in its own background process, so the main MATLAB window can look idle while work is going on. Progress messages appear in the MATLAB command window, and CAT12 writes a log file for each background process in your working directory; these logs help you identify failures.

![Screenshot of the MATLAB window just after a CAT12 batch was started. The Command Window at the bottom reads Running job 1 with the path of an image and Check catlog_main_20261224_143632_log01.txt for logging information, then the same for job 2 and log02. Above it, the MATLAB Editor has opened the log files as tabs; the one in front shows the MATLAB start-up banner and the line CAT parallel processing with MATLAB PID.](images/m4-cat12-running.jpg)

*Just after pressing Run, from the two-brain run of Module 4. With 8 processes you get eight jobs and eight logs, `catlog_main_DATE_TIME_log01.txt` to `..._log08.txt`, saved in MATLAB's current folder and opened as tabs in the MATLAB Editor. The `>>` prompt coming back does not mean the work is done. A small window titled **CAT-Preprocessing** with a progress bar also opens; do not judge progress by it alone. In this two-brain test it still read 0% twelve minutes after the start, while the logs showed both brains well under way.*

A practical approach is to come back later and check the MATLAB session directly rather than expecting an email notification.

---

## Step 7: Check which subjects finished successfully

This is one of the most important parts of the workflow.

Do not assume that all 40 finished. In one earlier run of this dataset, only **27 of 40** subjects finished on the first attempt, and the remaining **13** had to be run again. A subject that did not finish is **not ready** for group-level analysis.

### How to tell whether a subject finished

For a completed subject, the subject's `anat` folder should usually contain:

- Output directories such as `label`, `mri`, and `report`; `surf` is not required when surface estimation is disabled
- a **CAT report PDF** in the report directory

A completed subject typically has a file like this:

```text
anat/report/catreport_sub-XXXX_T1w.pdf
```

If the CAT report is present, preprocessing likely completed successfully.

### What failed output often looks like

A failed subject may have:

- only a few files in the `anat` folder
- no CAT report

### Practical rule

Do **not** move on to group-level statistics until you know exactly which subjects finished and which did not.

---

## Step 8: Reprocess any failed subjects

If all subjects completed successfully, skip this step.

If some subjects failed, identify the incomplete cases and rerun **only those subjects**.

### How to identify missing subjects

You can do this in either of two ways:

1. inspect subject folders one by one for missing CAT reports
2. use a terminal command to list incomplete cases automatically

From your VBM directory, a command like this can help:

```bash
for d in Con/sub-*/ Sz/sub-*/; do
    [ -d "$d" ] || continue
    reports=$(find "${d}anat" -type f -name 'catreport_*.pdf' -print)
    if [ -z "$reports" ]; then
        echo "Check this subject; no CAT report found: $d"
    fi
done
```

This command assumes:

- your group folders are named `Con` and `Sz`
- subject folders are named like `sub-001`

If your folder names differ, update the command accordingly. A report is a useful check, not proof of success: also inspect the MATLAB log, the expected `mwp1` image, and the quality report. If your CAT version uses a different output layout, ask the instructor to locate those outputs before rerunning subjects.

### Reprocessing workflow

To rerun failed cases:

1. go back to **CAT12 > Segment > Volumes**
2. select **only the failed subject scans**
3. run segmentation again

Repeat until all intended subjects finish successfully.

---

## Step 9: Smooth the gray matter images

After preprocessing is complete, the next step is to smooth the gray matter images.

### Why smoothing matters

Smoothing averages signal across neighboring voxels. In practice, this helps reduce noise and makes the data more appropriate for voxelwise statistical testing. This is conceptually similar to smoothing in functional MRI analyses.

For this tutorial, we are working with volumetric data, so we will use a smoothing kernel that is also common in fMRI workflows.

### How to smooth the images in SPM12

Dr. Jahn's [preprocessing page](https://andysbrainbook.readthedocs.io/en/latest/CAT12/CAT12_03_Preprocessing.html) has real screenshots of this step if you want to compare.

In the SPM12 GUI:

1. click **Smooth** in the SPM menu window (the window with the rows of buttons, not the CAT12 window)
2. double-click **Images to smooth**
3. navigate to your own `Module7/vbm` directory
4. enter `^mwp1.*\.nii$` in the **Filter** field and press Enter (this excludes already-smoothed `smwp1` images)
5. click **Rec** to recursively find the files; the count of selected files should be 40
6. once the images are loaded, click **Done**
7. keep the default smoothing kernel (**FWHM**) at `[8 8 8]`
8. click the green **Run** arrow to run the job

Each smoothed image is written beside the image it came from, with an `s` added to the front of its name (`smwp1...`).

Run smoothing once for this kernel. If the expected `smwp1` images already exist, inspect and reuse them; do not smooth them again or copy the whole dataset for another model.

The CAT12 manual recommends a smoothing kernel in the range of **6–8 mm**. For this tutorial, keep the default value of **[8 8 8]**.

### What to check

This step should finish quickly. After it is done, check the output with **Check Reg**: load one smoothed image (`smwp1...`) and the unsmoothed image it came from (`mwp1...`) side by side. Check Reg shows at most 24 images at once, so do not try to load all 40.

The smoothed image should look visibly more blurred than the unsmoothed version. That blurring is expected and confirms that the smoothing step was applied successfully.

---

## Step 10: Extract total intracranial volume (TIV)

Once preprocessing is complete, extract **total intracranial volume (TIV)**.

### Why TIV matters

People differ in overall head and brain size. Even after spatial normalization, those differences can still influence the VBM results. Including TIV as a covariate helps account for those global size differences.

### How to extract TIV in CAT12

From the CAT12 window:

1. click **Get TIV** (in some CAT12 versions the button is called **Estimate TIV**, under Statistical Analysis)
2. double-click **XML files**; the filter is already set to find `.xml` files
3. navigate to your top-level `vbm` folder, the one that contains both `Con` and `Sz`, and click **Rec** to search all subfolders
4. click **Done**, leave the output setting on TIV only, then click the green **Run** arrow

CAT12 writes one small XML file per subject (named `cat_sub-..._T1w.xml`, in each subject's `report` folder) that records the volumes it measured. Selecting from the top-level folder lists the `Con` subjects first and the `Sz` subjects second, which is the same order you will use for the scans in Step 11.

In the example dataset, CAT12 should find **40 XML files** and then save a summary file such as:

```text
TIV.txt
```

### What to check

Open the TIV output file and confirm:

- there is **one TIV value per successfully processed subject**
- the number of rows matches the number of subjects you plan to analyze
- the **order of TIV values matches the order of subjects in your second-level model**

That last point is critical. A correct TIV file in the wrong subject order is still wrong.

---

## Step 11: Set up the second-level group model

After preprocessing, smoothing, and TIV extraction are complete, you are ready to build the group-level model.

### Two ways to set up the group analysis

You have two options for setting up a group-level analysis:

1. click **Basic Models** in the **CAT12** GUI
2. click **Specify 2nd-level** in the **SPM** GUI

These are essentially doing the same thing. The main difference is that **CAT12 Basic Models** uses a **factorial design** by default. That design can be modified to do the same type of analysis as a two-sample t-test in SPM by specifying the appropriate factors and levels.

For this tutorial, use **CAT12 > Basic Models**.

### Create the second-level output directory

Before opening the model, use the MATLAB terminal to navigate to your `vbm` directory, and then create a new folder for the second-level analysis:

```matlab
mkdir 2ndLevel
```

This directory will store the design matrix and model outputs for the group analysis.

### Open Basic Models and set the output directory

In the CAT12 GUI:

1. click **Basic Models**; the Batch Editor opens with the modules for this step listed at the left
2. double-click **Directory**
3. select the new folder you just created: `2ndLevel` (select it so that it appears in the list of selected items at the bottom, then click **Done**; if clicking the name moves you into the folder instead, click the single dot `.` in the right-hand list, which stands for "the folder I am in")

![Screenshot of the SPM Batch Editor, here for the Smooth step. The Module List at the left holds one module, Smooth, marked with an X because a setting is missing. At the right, the settings of the current module: Images to smooth (marked with an X), FWHM 8 8 8, Data Type, Implicit masking and Filename prefix. Below is the Specify button, and at the bottom a box that explains the selected setting.](images/m7-batch-editor.jpg)

*The Batch Editor for the Smooth step (Step 9). Every SPM and CAT12 step uses this same window. Its menu bar and the green Run arrow are at the top of the window, above the part shown.*

How to read the Batch Editor: the **module list** at the left shows the steps that will run, in order. Clicking a module shows its settings at the right. A setting marked **<-X** still needs a value, and the green **Run** arrow stays gray until none are left. To fill in a setting, click it once and then click **Specify...**. Double-clicking the setting does the same thing, but over the remote connection a double-click is sometimes not recognized; if nothing happens, use **Specify...**.

### Define the factor

Under **Factors**:

1. change the **Name** to `Group`
2. set the number of **Levels** to `2`

This creates a two-group design.

### Create the group cells

Under **Cells**:

1. click **New: Cell**
2. for the first cell, click **Levels** and enter `1`
3. double-click **Scans**
4. navigate to the `Con` directory
5. in the **Filter** field, type `^smwp1.*\.nii$`
6. click **Rec**; you should see 20 files
7. click **Done**

Then repeat the same process for the second group:

1. click **New: Cell**
2. set **Levels** to `2`
3. double-click **Scans**
4. navigate to the `Sz` directory
5. in the **Filter** field, type `^smwp1.*\.nii$`
6. click **Rec**; you should see 20 files
7. click **Done**

This assigns the smoothed gray matter maps for the **Con** group to level 1 and the **Sz** group to level 2.

### Add TIV as a covariate

In the **Covariates** field:

1. select **New: Covariate**
2. double-click **Name** and enter `TIV`
3. double-click **Vector**
4. copy and paste the values from the `TIV.txt` file you generated earlier

Leave the remaining covariate defaults unchanged.

### Check the masking setting

Under **Masking**, look at **Threshold masking**. The CAT12 manual recommends **Absolute** with a value of **0.1**, which keeps voxels with very little gray matter (outside the brain, or deep in white matter) out of the analysis. If it is set to something else, change it to Absolute, 0.1.

### Check design orthogonality and homogeneity

When you use **CAT12 Basic Models**, CAT12 automatically includes another module called **Check design orthogonality and homogeneity**.

This step loads the design file you just created and checks for problems such as high correlations between covariates and other regressors in the model. Leave the defaults unchanged for this tutorial.

### Add model estimation to the same batch

To save time and make the workflow more efficient, add the estimation step to the same batch instead of running it separately afterward.

In the Batch Editor menu, click:

**SPM -> Stats -> Model Estimation**

This adds a **Model Estimation** module to the batch.

Then:

1. click the new **Model Estimation** module
2. highlight the **Select SPM.mat** field
3. click **Dependency** in the lower-right corner of the Batch Editor
4. select the `SPM.mat` dependency from the **Factorial design specification** module

This tells SPM to estimate the model that you just specified in the previous step.

---

## Step 12: Define contrasts and run the batch

After adding the model estimation step, add the contrast manager so the design, estimation, and contrasts can all be run in one batch.

### Add the Contrast Manager

In the Batch Editor menu, click:

**SPM -> Stats -> Contrast Manager**

This adds a **Contrast Manager** module to the batch.

Then:

1. click the **Contrast Manager** module
2. highlight the **Select SPM.mat** field
3. click **Dependency**
4. select the `SPM.mat` file from the **Model Estimation** step

This links the contrast manager to the model that was just estimated.

### Define the group contrasts

Click on **Contrast Sessions**, then click **New: T-contrast** in the box below the settings. Do this twice, so that there are **two new T-contrasts**. Each one has a **Name** and a **Weights vector** to fill in.

Because the **Con** group was entered first and the **Sz** group was entered second, the first contrast weight corresponds to **Con** and the second corresponds to **Sz**.

#### Contrast 1: Con > Sz

For the first T-contrast:

- **Name**: `Con-Sz`
- **Weights**: `1 -1`

This tests for regions in which the Con group shows greater gray matter values than the Sz group.

#### Contrast 2: Sz > Con

For the second T-contrast:

- **Name**: `Sz-Con`
- **Weights**: `-1 1`

This tests for regions in which the Sz group shows greater gray matter values than the Con group.

### Run the full batch

Once everything is connected:

1. review the batch carefully: click each module in the module list and check that no setting is still marked **<-X**
2. confirm that the correct scans are in each group
3. confirm that the TIV values are in the correct subject order
4. save the batch (**File**, then **Save Batch**) in your `2ndLevel` folder as `group_batch.mat`
5. click the green **Run** arrow

SPM/CAT12 will then:

1. specify the factorial design
2. check design orthogonality and homogeneity
3. estimate the model
4. generate the contrasts

After the batch finishes, you can move on to reviewing the statistical results.

---
## Step 13: Review the results carefully

Once the model is estimated and contrasts are run, open the results and review the statistical maps and tables carefully.

### How to open the results

1. In the SPM12 menu window, click **Results**.
2. Select the `SPM.mat` file in your `2ndLevel` folder and click **Done**.
3. In the contrast manager, click the contrast `Con-Sz`, then **Done**.
4. SPM asks a series of questions at the bottom of its window. Answer:
   - **apply masking:** `none`
   - **p value adjustment to control:** `FWE`
   - **p value (FWE):** `0.05`
   - **extent threshold {voxels}:** `0`
5. The Graphics window now shows the **glass brain** (a see-through brain viewed from the side, the back and the top, with every surviving voxel drawn in gray or black) and, beside it, the design matrix.
6. To list the clusters in a table, click **whole brain** in the results panel at the lower left of the screen (under **p-values**). The table appears below the glass brain.
7. To see clusters on anatomy, use the **overlays...** menu in the same panel, choose **sections**, and select `single_subj_T1.nii` from the `spm12/canonical` folder.

### If little or nothing appears

With 20 people per group, it is common for few or no voxels to survive family-wise error (FWE) correction, which is strict. **That is a result, not a mistake.** Record what you see, then look again in a more lenient, exploratory way: click **Results** again and this time answer `none` for the p value adjustment, `0.001` for the p value, and `50` for the extent threshold. Anything that appears only at this uncorrected threshold should be described as exploratory.

### What the colors and numbers mean

- For the contrast `Con-Sz` (weights `1 -1`), a cluster means **more** gray matter volume in controls than in patients at that location. `Sz-Con` shows the opposite direction.
- In the results table, the **peak-level T** is the size of the group difference at the strongest voxel, **p(FWE-corr)** is its corrected p value, and **kE** is the cluster size in voxels. The three numbers at the right are the location in MNI coordinates (millimeters).

### At minimum, check the following

- the design matrix looks reasonable
- the subject count matches the subjects you intended to analyze
- covariates were entered correctly
- the contrast direction matches your coding
- significant clusters are anatomically plausible

### Important caution

A significant cluster is only meaningful if the preprocessing and model setup were correct. Subject-order mistakes, missing subjects, or mismatched TIV values can invalidate the analysis.

---

## Recommended beginner checklist

Use this checklist before trusting your results.

### Data setup

- [ ] I staged the original scans once in my own Module7/vbm directory.
- [ ] I am not working in the shared directory.
- [ ] My two groups are in separate folders.

### MATLAB / SPM / CAT12 setup

- [ ] MATLAB launched successfully.
- [ ] SPM12 opens when I type `spm`.
- [ ] CAT12 appears in the SPM toolbox menu.

### Segmentation

- [ ] I selected only the original `sub-*_T1w.nii` working images recursively.
- [ ] The total number of selected files matches what I expected.
- [ ] CAT12 finished processing all intended subjects.
- [ ] Each completed subject has a CAT report.

### Reprocessing

- [ ] Any failed subjects were identified.
- [ ] Failed subjects were rerun until complete.

### TIV and statistics

- [ ] I extracted TIV values.
- [ ] TIV order matches subject order.
- [ ] My second-level factor has two levels.
- [ ] I assigned the correct group scans to each cell.
- [ ] My contrasts match my group coding.

---

## Common problems and fixes

### Problem 1: SPM does not open

**Cause:** SPM12 is not on the MATLAB path.

**Fix:** Add the correct SPM12 folder using **Set Path** and save the path to a writable location such as your home directory.

### Problem 2: CAT12 is missing from the toolbox

**Cause:** The wrong SPM folder was added, or CAT12 is not included in that installation.

**Fix:** Recheck the SPM12 location and make sure CAT12 is present.

### Problem 3: CAT12 does not find all expected MRI files

**Cause:** Wrong folder, wrong file filter, incomplete copy, or recursive selection was not used.

**Fix:** Go back to your copied VBM folder, use the correct filter, enable recursive selection, and confirm all files copied correctly.

### Problem 4: Some subjects do not finish processing

**Cause:** CAT12 preprocessing failed for those cases.

**Fix:** Look for missing CAT reports, identify the failed subjects, and rerun segmentation on just those subjects.

### Problem 5: MATLAB cannot save the path

**Cause:** You are trying to write to a protected location.

**Fix:** Save the path to your home directory or another writable location.

### Problem 6: MATLAB 2025b crashes or behaves unpredictably

**Cause:** There might be a compatibility problem with that version.

**Fix:** Use MATLAB 2024b unless you know a newer version works in your setup.

---

## Plain-language summary

A VBM analysis with CAT12 has two major stages.

First, you preprocess each subject's structural scan with CAT12. This produces a file with only gray matter of the brain that has been lined up with a reference brain. Before doing any statistics, you must confirm that every intended subject actually finished and rerun any failures.

Second, you build a statistical model using the processed scans, assign scans to groups, and include covariates such as TIV. If your subject order and covariate order are correct, you can then test for group differences across the brain.

---

## Final advice

The most common beginner mistakes in this workflow are usually **organizational**, not technical.

They include:

- working in the wrong directory
- selecting the wrong files
- missing failed preprocessing cases
- mismatching subject order between scans and covariates
- forgetting which group was coded first

If you stay organized and verify each step before moving on, you avoid most of the serious problems.

## What You Turn In

For this assignment, upload a screenshot of the SPM results for the contrast **`Con-Sz`**, showing the glass brain and the results table (Step 13, items 5 and 6). Take it with your own computer's screenshot tool (on Windows, Windows key + Shift + S; on a Mac, Command + Shift + 4); MATLAB is running inside your browser, so this captures it like any other web page. In your submission comment, state the threshold you used (for example "FWE 0.05, extent 0" or "uncorrected 0.001, extent 50") and, in one sentence, what the result means.

**Understanding check (part of this assignment).** Also complete the **Module 7 understanding check** in Canvas by the same due date. It has five multiple-choice questions on the main ideas of this page and two short answers about your own results, so do it after you have viewed your results. Keep this page open while you answer, along with the SPM results for `Con-Sz` at both thresholds described in the Results step (FWE 0.05, and uncorrected 0.001 with a 50-voxel extent). The "Check your understanding" questions on this page are practice for it.

## Check your understanding

1. For `Con-Sz`, does a cluster mean more or less gray matter volume in patients?
2. How many voxels survive FWE 0.05, and how many at uncorrected 0.001? Why are those numbers so different?
3. The model has no age or sex covariate. How could that change your conclusion?

## Optional videos

You do not need these. Where a video's paths or MATLAB version differ from this page, follow this page.

- Walk-through of this module, recorded in an earlier year: https://youtu.be/02gFRDUjlhY
- A comparison of FreeSurfer with VBM: [https://www.youtube.com/watch?v=TT8FJUq-QKo](https://www.youtube.com/watch?v=TT8FJUq-QKo)

## Keep one set of preprocessing results

For another contrast, use the existing model where appropriate. For a different model, make a small, clearly named model directory under `Module7/vbm` and select the existing smoothed images; do not duplicate `Con` and `Sz`. Keep the image paths unchanged because SPM batches and `SPM.mat` refer to them.

Keep your working scans, CAT outputs, reports, TIV values, saved batches, and statistical results through grading. Reprocess only failed subjects after checking their logs. Do not delete intermediate files during an active job. After grading, use the instructor's cleanup instructions rather than removing files that a saved model may still need.
