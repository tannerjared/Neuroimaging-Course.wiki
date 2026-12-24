# Module 9: Resting-State fMRI with CONN

## What this module is

In this module you take resting-state fMRI scans from a small set of participants, clean them, measure how strongly brain regions' activity rises and falls together (functional connectivity), and test a group-level question. The work spans the three CONN weeks.

[CONN](https://web.conn-toolbox.org/) is a MATLAB toolbox for functional connectivity analysis. It uses SPM, one of the most influential fMRI software packages, for parts of preprocessing, and adds its own denoising, connectivity measures and group statistics.

In this assignment CONN does the preprocessing itself. fMRIPrep, which you will see mentioned in papers and in the syllabus, is a separate preprocessing pipeline whose output CONN can also read; we discuss it in class but do not run it here.

**Everything you need is written on this page.** The videos listed near the end are optional and were recorded in earlier years with other settings.

**Due:** with the other Block 2 assignments (see the syllabus for the date).

## The stages, and how you know each one worked

This assignment will take multiple hours to finish, although you do not need to be at the computer for much of that. This table is the map; Steps 1 to 9 below give every click.

| Stage | Where in CONN | What you do | You are done when |
| --- | --- | --- | --- |
| 1. Setup | **SETUP** tab | Enter the number of subjects and each subject's repetition time; point CONN to each subject's structural and functional images; keep the default regions of interest (`networks` and `atlas`); add the second-level covariates | Every subject shows a structural and a functional image, and each covariate has one value per subject |
| 2. Preprocessing | **Run Preprocessing** button, lower left of Setup | Run the default preprocessing pipeline for volume-based analyses (direct normalization to MNI space). When CONN asks for the slice order, choose **BIDS** | The jobs finish without errors and the functional images overlay correctly on the structural image in the quality plots |
| 3. Quality check | **Tools**, then **QA plots**; and the Quality Control panel of the Denoising tab | Look at registration and motion for each subject | You can say which subject moved most and whether you would keep them |
| 4. Denoising | **DENOISING & QUALITY CONTROL** tab | Keep the default confounds and band-pass filter; click **Apply and Continue** | The histogram of connectivity values after denoising is narrower and centered near zero compared with before |
| 5. First-level | **ANALYSES (1st-level)** tab | Keep the default seed-to-voxel and ROI-to-ROI analyses; click **Apply and Continue** | Each subject has a connectivity map for the seed you choose |
| 6. Second-level | **RESULTS (2nd-level)** tab | Choose the subject effect or covariate, the condition and the seed; view results | You have a thresholded group map or ROI-to-ROI figure to screenshot |

<!-- INSTRUCTOR: the names of tabs, sections, buttons and windows in Steps 2 to 8 were checked on 2026-12-24 in CONN 25.b on HiPerGator (your MATLAB R2024b session, the finished 20-subject test project), and the pictures are screenshots from that session. Not exercised there, because they would have changed the project: creating a new project (Step 1), Import, starting any processing, the QA plots window, and switching to ROI-to-ROI. Those steps still come from the CONN documentation and are marked. -->

## Set up one CONN workspace

Use one writable `Module9` folder in your student directory: `/blue/psb4353c/share/students/$USER/Module9`.

### The class dataset

- **Shared data:** `/blue/psb4353c/share/data/Module9/rsfMRI_dataset.zip`
- **What is inside:** a folder named `rsfMRI_Class` with 14 participants: 7 controls (IDs starting `sub-CON`) and 7 patients with a brain tumor, scanned before surgery (IDs starting `sub-PAT`). Each has one T1-weighted image in `ses-preop/anat` and one resting-state image in `ses-preop/func`.
- **Subjects to use:** all 14. Some ID numbers are skipped, because the class uses part of a larger public dataset.
- **Covariates:** `rsfMRI_Class/participants.tsv`. It has one row per participant, in the same order as the folders, with age, sex and other measures. Group (control or patient) comes from the ID.

<!-- INSTRUCTOR: reduced from 20 to 14 participants on 2026-12-24 to save space (make_module9_14.sh). Kept: sub-CON01, 02, 03, 04, 07, 08, 11 and sub-PAT01, 02, 06, 08, 14, 15, 17. Both groups have a mean age of 59.1 and four scans at 2.1 s and three at 2.4 s. Left out: sub-CON05, 06, 09 and sub-PAT03, 10, 13. The original ZIP is in imagingClass_instructor/Module9. -->

### Copy the data once

Paste this whole block into your Terminal. It makes your `Module9` folder and extracts your own copy of the images into it. CONN writes new files beside the images, which is why this module needs a private copy. The block stops if `Module9` already exists, so a second run cannot overwrite your work.

```bash
bash <<'BASH'
set -euo pipefail
archive=/blue/psb4353c/share/data/Module9/rsfMRI_dataset.zip
base=/blue/psb4353c/share/students/$USER/Module9
test -r "$archive" || { echo "STOP: Cannot read $archive. Contact the instructor."; exit 1; }
if [ -e "$base" ] || [ -L "$base" ]; then
    echo "STOP: $base already exists. Reuse your existing Module9 folder."
    exit 1
fi
mkdir -p "$(dirname "$base")"
mkdir "$base"
unzip -q "$archive" -d "$base"
test -d "$base/rsfMRI_Class" || { echo "STOP: The ZIP layout differs from this page. Ask the instructor."; exit 1; }
ls "$base/rsfMRI_Class"
BASH
```

**Check:** the last command lists 14 folders whose names start with `sub-`, plus `participants.tsv`, an empty `derivatives` folder and a few small text files.

Do not copy preprocessed data, another student's project, or the entire course directory.

Use the shared SPM/CONN installations rather than copying software into Module9. Save your CONN project in your own Module9 directory. When returning to the assignment, open that project; do not start another full project or repeat completed preprocessing. Use the same project's second-level tools for additional analyses.

Keep both the project `.mat` file and its associated data/results folders through grading. A project file alone is not a backup of the images it refers to. Do not move those folders, remove intermediates during processing, or delete files to save space without checking their role with the instructor. See [Managing course storage](Managing-course-storage).

### The 14 participants, in CONN's order

CONN numbers subjects 1 to 14. If you load the images as described in Step 3, the numbers match the folders in alphabetical order, as in this table. You will need it whenever CONN says "Subject 5" and you want to know who that is.

| CONN subject | Folder | Group | Repetition time (s) |
| --- | --- | --- | --- |
| 1 | `sub-CON01` | Control | 2.1 |
| 2 | `sub-CON02` | Control | 2.1 |
| 3 | `sub-CON03` | Control | 2.1 |
| 4 | `sub-CON04` | Control | 2.1 |
| 5 | `sub-CON07` | Control | 2.4 |
| 6 | `sub-CON08` | Control | 2.4 |
| 7 | `sub-CON11` | Control | 2.4 |
| 8 | `sub-PAT01` | Patient | 2.1 |
| 9 | `sub-PAT02` | Patient | 2.1 |
| 10 | `sub-PAT06` | Patient | 2.1 |
| 11 | `sub-PAT08` | Patient | 2.1 |
| 12 | `sub-PAT14` | Patient | 2.4 |
| 13 | `sub-PAT15` | Patient | 2.4 |
| 14 | `sub-PAT17` | Patient | 2.4 |

The repetition time (TR) is the time the scanner takes to collect one whole-brain volume. It is not the same for everyone in this dataset. The values come from the column `fmri TR` in `participants.tsv`, which gives them in milliseconds (2100 or 2400); CONN wants seconds.

<!-- INSTRUCTOR: repetition times are 2.1 s for sub-CON01 to 04 and sub-PAT01, 02, 06, 08, and 2.4 s for the rest. They agree across participants.tsv, the JSON files and the image headers. A CONN 25.b batch run with one value per subject and BIDS slice timing finished without errors on 2026-12-24 (20 participants). -->

## Start MATLAB and CONN

1. In Open OnDemand, go to **Interactive Apps** and select **MATLAB**. Use the class account and the same MATLAB version as in Module 7. Request 4 cores, 16 GB of memory, and as many hours as you plan to work in one sitting (up to 4). The heavy processing does not run in this session: CONN sends it to the cluster as separate jobs (see Step 2).

<!-- INSTRUCTOR: 4 cores and 16 GB is my suggestion for running the CONN window while jobs go to Slurm. Change it to what you used. -->
2. When MATLAB has finished starting, type these lines in the Command Window:

```matlab
addpath('/blue/psb4353c/share/data/neurotools/spm12')
addpath('/blue/psb4353c/share/data/neurotools/conn')
cd(fullfile('/blue/psb4353c/share/students', getenv('USER'), 'Module9'))
conn
```

The CONN window opens. MATLAB does not expand `$USER` in a path you type into a file-selection window. Use your actual Gatorlink ID there.

## The CONN window

Take a minute to find these parts of the window before you start. The steps below refer to them by name. CONN writes most of its labels in capital letters.

![Screenshot of the CONN window with the Setup tab open on the Structural section. The menus Project, Tools and Help are at the top left, the four tabs across the top, the list of Setup sections down the left side, the list of subjects and a brain image in the middle, and at the right the panel for importing files, with its Import and Find buttons and its path, files and filter boxes.](images/m9-conn-setup.jpg)

- **Menus** at the top left: **Project** (new, open, save), **Tools** (cluster settings, quality plots) and **Help**.
- **Four tabs** across the top, one per stage, used from left to right: **SETUP**, **DENOISING & QUALITY CONTROL**, **ANALYSES (1st-level)**, **RESULTS (2nd-level)**. A tab cannot be used until the stage before it has been run.
- On the SETUP tab, a **list of sections down the left side**: BASIC, STRUCTURAL, FUNCTIONAL, ROIs, CONDITIONS, COVARIATES (1st-level), COVARIATES (2nd-level), OTHER IMAGING DATA, OPTIONS.
- At the **lower left**, **Run Preprocessing**. At the **lower right**, the button that begins **Apply and Co...** (Apply and Continue). On every tab that button means "run this stage and move to the next tab".
- **Some controls are hidden until you point at them.** In the picture, the **Import** and **Find** buttons and the **path**, **files** and **filter** boxes at the right appear only while the mouse pointer is over that panel. If this page names a button you cannot see, move the pointer over that part of the window.
- If the window is small, CONN shortens its labels with dots (`Proj...`, `COVARIATES (2nd-le...`). Make the MATLAB session's browser window as large as you can, then double-click the CONN window's title bar to maximize it.

## Step 1: Create your project (first time only)

A CONN project is one `.mat` file plus a folder with the same name that holds the results.

1. Open the **Project** menu and choose **New**. If the menu offers more than one kind of new project, choose **New (blank)**.
2. In the window that opens, go to your `Module9` folder, type the name `conn_module9`, and save.
3. **Check:** in the MATLAB Command Window, type `ls`. You should see `conn_module9.mat` next to `rsfMRI_Class`.

Save your work now and then with **Project**, then **Save**.

**When you come back another day:** start MATLAB and CONN as above, then choose **Project**, then **Open**, and select `conn_module9.mat`. Do not make a new project.

## Step 2: Check the cluster profile

CONN can send its processing to HiPerGator as batch jobs, the same kind of job you submit with `sbatch`. For that it needs a **profile**: a short description of how to submit a job here. You set it once.

1. In CONN, open the **Tools** menu, point to **HPC settings**, and choose **Configuration**. A window named "Distributed computing settings" opens.
2. Open the **Profiles** list at the top. If it has a profile named `HPC Slurm`, select it. If not, click **New** at the bottom of the window to make one.
3. Compare the fields with the table below. Type the text in the right-hand column into the field named on the left, replacing what is there if it differs.

| Field in CONN | Type exactly this |
| --- | --- |
| Profile name | `HPC Slurm` |
| Command used to submit a job | `sbatch --job-name=JOBLABEL --error=STDERR --output=STDOUT OPTS SCRIPT` |
| Command used to delete a submitted job (optional) | `scancel JOBID` |
| Command used to check the status of a submitted job (optional) | `squeue --jobs=JOBID` |
| Additional submit settings (optional), the **in-file** box | the four lines below |

```text
#SBATCH --time=20:00:00
#SBATCH --mem=16gb
#SBATCH --account=psb4353c
#SBATCH --qos=psb4353c-b
```

The words in capitals (`JOBLABEL`, `STDERR`, `STDOUT`, `OPTS`, `SCRIPT`, `JOBID`) are placeholders that CONN fills in by itself. Type them as they are. The four `#SBATCH` lines are the same kind of line you wrote at the top of your Module 3 script: a time limit, memory, the class account and the burst QOS. Leave the **in-line** box empty. The in-file box is small; it scrolls as you type the four lines.

![Screenshot of CONN's Distributed computing settings window. From top to bottom: the Profiles list showing HPC Slurm, the Test profile button and the Default profile checkbox, the profile name, the three command boxes, the in-line and in-file boxes for additional submit settings, four checkboxes, and the New, Delete, Save and Exit buttons.](images/m9-conn-hpc-settings.jpg)

4. **Check the Default profile box.** If you'd like, also check **check job status automatically**.
5. Click **Test profile**. CONN submits a tiny test job and waits for it, which can take a few minutes. You want the message that the test finished correctly. If it fails, read the fields again for a typing mistake (a missing dash is the usual cause), then ask the instructor.
6. Click **Save**, then **Exit**.

<!-- INSTRUCTOR: the window and its fields were checked in CONN 25.b; the picture is your own HPC Slurm profile. The profile is stored per user (your log shows it loaded from your home folder), so each student needs it unless it is saved for everyone. You could remove this whole step for students by saving the profile in the class copy of CONN: with the profile set up, the MATLAB command conn jobmanager setdefault 'HPC Slurm' save all stores it in the CONN installation folder for every user (CONN documentation, "hpc configuration"). Not tried here. -->

## Step 3: Setup

Click the **SETUP** tab. Work down the sections on the left.

### Basic

Click **BASIC** and fill in:

- **Number of subjects:** `14`
- **Number of sessions or runs:** `1`
- **Repetition Time (seconds):** type the 14 values from the table above, in order, separated by spaces:

```text
2.1 2.1 2.1 2.1 2.4 2.4 2.4 2.1 2.1 2.1 2.1 2.4 2.4 2.4
```

- **Acquisition type:** leave it on **Continuous**.

### Structural (the T1-weighted images)

The picture in "The CONN window" above shows this section.

1. Click **STRUCTURAL**.
2. In the **Subjects** list, click Subject 1, then hold Shift and click Subject 14, so that all 14 are highlighted.
3. Move the mouse pointer over the panel at the right ("Import structural data files from"), so that its buttons and boxes appear.
4. Tell the panel where the data are: click the text beside **path :**, replace it with the path of your `rsfMRI_Class` folder (with your actual Gatorlink ID), and press Enter. The list above now shows `derivatives` and the 14 `sub-` folders. You can also move through folders by double-clicking them in that list; `..` goes up one level.

```text
/blue/psb4353c/share/students/YOUR_GATORLINK/Module9/rsfMRI_Class
```

5. Click the text beside **filter :**, replace it with `T1w`, and press Enter. Then click **Find**. CONN searches the folders below `rsfMRI_Class` and lists the T1-weighted images it finds.
6. Click the first file in that list, then hold Shift and click the last, so that all 14 are highlighted.
7. Click **Import**. A message should say that 14 files have been assigned to 14 subjects. Click **OK**.
8. **Check:** click Subject 1, Subject 5 and Subject 8 in turn. The file name shown should contain `sub-CON01`, `sub-CON07` and `sub-PAT01`, as in the table above, and a brain should appear in the middle of the window.

**If Find lists nothing,** assign the images one subject at a time instead: click one subject, double-click that participant's folder in the list at the right, then `ses-preop`, then `anat`, click the file whose name ends in `T1w.nii.gz`, and click **Import**. Go back up with `..` and repeat for the next subject.

<!-- INSTRUCTOR: checked in CONN 25.b: the panel appears on mouse-over; path and filter are edited in place; the folder list and the Import and Find buttons are as described. Not confirmed: Find. In your finished test project (path set to rsfMRI_Class, filter T1w) clicking Find left the folder list unchanged, and I did not click Import because that would have changed the project. Please try steps 5 to 7 once on a fresh copy; if Find needs a different filter, correct step 5. -->

### Functional (the resting-state images)

1. Click **FUNCTIONAL**.
2. Select all 14 subjects again (click the first, Shift-click the last).
3. With the pointer over the right-hand panel, change the **filter** from `T1w` to `bold`, press Enter, and click **Find**.
4. Select all 14 files in the list and click **Import**. The message should again say that 14 files have been assigned to 14 subjects.
5. **Check:** click a few subjects. Each shows a row of slices: the first volume of the scan at the left and the last at the right.

If either message gives a number other than 14, look at what **Find** listed. The usual causes are a path that is one folder too high or too low, or a filter typed with a different spelling. The one-at-a-time method above works here too, in each participant's `ses-preop/func` folder.

### ROIs, CONDITIONS and COVARIATES (1st-level): look, but change nothing

- **ROIs** lists the regions CONN will use: Grey Matter, White Matter and CSF (filled in during preprocessing), then `networks` (the main points of well-known resting-state networks, such as the default mode network) and `atlas` (a set of anatomical regions covering the brain).
- **Conditions** has one condition, `rest`, covering the whole scan. That is correct for resting-state data.
- **Covariates (1st-level)** is empty for now. Preprocessing fills it with each subject's head-motion measurements.

### Covariates (2nd-level): tell CONN who is in which group

Second-level covariates are facts about each participant, one number per subject, in subject order. CONN has already made one, `AllSubjects`, which is 1 for everybody.

1. Click **COVARIATES (2nd-level)**. The list shows `AllSubjects`; after preprocessing it will also show covariates that CONN adds by itself, whose names start with `QC_`.
2. Add a new covariate with the small **+** at the lower left of the covariate list.
3. Under **Covariate name** type `Control`, and under **Values** type these numbers, which are 1 for the seven controls and 0 for the seven patients:

```text
1 1 1 1 1 1 1 0 0 0 0 0 0 0
```

4. Add another, named `Patient`:

```text
0 0 0 0 0 0 0 1 1 1 1 1 1 1
```

5. *(Recommended.)* Add `Age`, with the 14 ages from `participants.tsv`, in the order of the table above. To see the file, type this in a Terminal and use the arrow keys to move around (press `q` to leave):

```bash
column -t -s $'\t' /blue/psb4353c/share/students/$USER/Module9/rsfMRI_Class/participants.tsv | less -S
```

You can add or change second-level covariates at any time, even after everything has been processed. Nothing has to be rerun.

![Screenshot of the second-level covariates section of CONN's Setup tab. The list at the left holds AllSubjects, Control, Patient and Age, followed by covariates added by CONN whose names begin with QC. At the right are the covariate's name and its values, one per subject, and the plus sign for adding a covariate is at the lower left of the list.](images/m9-conn-covariates.jpg)

*From a finished project with 20 participants; yours has 14 values in each covariate.*

### Options

Leave **OPTIONS** as it is. CONN's default is to prepare all of its kinds of analysis, including voxel-to-voxel, and we keep that default.

<!-- INSTRUCTOR: decided 2026-12-24: students keep CONN's defaults, Voxel-to-Voxel included. The 42 GB per student estimate was scaled from a run that produced only the seed-to-voxel and ROI-to-ROI outputs, so it may be low if the voxel-to-voxel step writes much more. The 14-subject test run will show. -->

Now save: **Project**, then **Save**.

## Step 4: Preprocessing

Preprocessing lines up each person's volumes with one another (motion correction), corrects for slices being collected at different moments (slice timing), marks volumes with sudden movement (outlier detection), warps each brain to the standard MNI template (normalization), sorts tissue into gray matter, white matter and CSF (segmentation), and blurs the functional images slightly (smoothing).

1. On the SETUP tab, click **Run Preprocessing** (lower left).
2. A list opens, headed "Select pipeline (in bold) or individual preprocessing step". Click the first line, **DEFAULT PREPROCESSING PIPELINE for volume-based analyses (direct normalization to MNI-space)**, and click **OK**.

![Screenshot of CONN's list of preprocessing pipelines. The first line, DEFAULT PREPROCESSING PIPELINE for volume-based analyses, is highlighted, with OK and Cancel buttons below the list.](images/m9-conn-preproc-choose.jpg)

3. The window behind it now lists the 19 steps of that pipeline. Do not add, remove or reorder steps. Leave **Process all subjects** and **Process all sessions** checked.
4. At the lower right of that window is a list that says **local processing (run on this computer)**. Open it and choose **distributed processing (run on HPC Slurm)**. Then click **Start**.

![Screenshot of CONN's preprocessing window after the default pipeline was chosen. The steps are listed at the top, a description of the selected step is in the middle, and at the bottom are the Process all subjects and Process all sessions checkboxes, the list that says local processing (run on this computer), and the Start and Cancel buttons.](images/m9-conn-preproc.jpg)

![Close view of the same list opened, showing its four choices: local processing (run on this computer), queue/script it, distributed processing (run on HPC Slurm), and distributed processing (run on Background process).](images/m9-conn-preproc-where.png)

5. CONN asks a few questions. Answer as follows:

| CONN asks about | Your answer |
| --- | --- |
| Number of parallel jobs | `14` (one job per participant) |
| Slice order (slice timing) | **BIDS** |
| Outlier detection settings | keep the default, **intermediate settings** |
| Resolution of the output images | keep the defaults |
| Smoothing kernel | keep the default, `8` mm |

> **Slice order: choose BIDS.** The scanner records a brain volume one slice at a time, so slices in the same volume are measured at slightly different moments. Preprocessing corrects for this, and CONN asks how the slices were collected. Choose **BIDS**: CONN then reads the exact slice times from the `.json` file beside each scan. Those times are not the same for every participant, so do not pick one of the named orders.

<!-- INSTRUCTOR: the two windows above were checked in CONN 25.b; Start was not clicked, so the questions in the table are from the documentation and the batch run. Number of parallel jobs set to 14 by your decision on 2026-12-24; each job gets the 16 GB and 20 hours from the profile. The other answers are CONN's defaults, which the 2026-12-24 batch run used. -->

6. A window lists the jobs CONN submitted and their state (submitted, running, finished). The jobs now belong to the cluster, not to your MATLAB session. You can confirm that in a Terminal with `squeue -u $USER`.

**How long:** plan on a few hours, plus any time the jobs wait in the queue. You do not need to stay. You can leave CONN open, or save the project and close MATLAB; the jobs keep running either way. You can list them at any time with **Tools**, then **HPC settings**, then **Active/pending jobs**. When you open the project again, CONN tells you there are pending jobs and offers to show them. When all are finished, let CONN collect ("merge") the results when it asks.

**You are done when** every job shows as finished and these have changed on the SETUP tab:

- **FUNCTIONAL** shows the preprocessed images;
- **ROIs** shows a Grey Matter, White Matter and CSF image for each subject;
- **COVARIATES (1st-level)** now lists `realignment` (the six head-motion measurements for every volume), `QC_timeseries` (a summary of movement from one volume to the next) and `scrubbing` (the volumes marked as outliers).

If a job fails, do not start preprocessing again for everyone. Open the job window, read the log of the job that failed, and send the last lines to the instructor.

## Step 5: Quality check

You are looking for two things: did each brain end up lined up with the template, and who moved?

**Registration.**

1. Open the **Tools** menu and choose **QA plots**.
2. Click **Create new report** and give it any name, for example `after_preprocessing`.
3. Click **Create new plot**. Keep the plots that are already highlighted (they show the structural image and the functional image against the MNI template, and the motion over time) and click **Start**.
4. Click through the subjects. In the template plots, the outline of the template should follow the edge of each brain. A brain that is shifted, tilted or the wrong size compared with the outline did not register well.

Tumors and the swelling around them can make the patients' brains fit the template less well than the controls'. Note any participant where the fit looks poor.

**Motion.** Preprocessing also added some second-level covariates whose names start with `QC_`. Click **SETUP**, then **COVARIATES (2nd-level)**, and click each of these to see its 14 values, in subject order (the picture in Step 3 shows where they are listed):

- `QC_MeanMotion`: average movement from one volume to the next, in millimeters;
- `QC_MaxMotion`: the largest single movement;
- `QC_InvalidScans`: how many volumes were marked as outliers; `QC_ValidScans` is how many were kept.

Write down which subject has the largest `QC_MeanMotion` and use the table near the top of this page to find that participant's ID. A common rule in published studies is to exclude a participant whose mean movement is above about 0.5 mm, or who has lost more than a set fraction of their volumes (for example, more than a quarter). For this assignment you keep everyone, but you should be able to say who you would look at twice.

## Step 6: Denoising

Head motion, breathing and heartbeat all change the fMRI signal across the whole brain at once, which makes regions look more connected than they are. Denoising removes the part of each voxel's signal that can be predicted from those sources.

1. On the **SETUP** tab, click **Apply and Continue** (lower right).
2. A window asks what to run. Keep all subjects, choose **distributed processing (run on HPC Slurm)** again, and click **Start**. CONN now extracts the signal from every region for every subject. This is much shorter than preprocessing.
3. When it has finished, click the **DENOISING & QUALITY CONTROL** tab. The first time you open it, CONN spends a minute or so "Creating QC displays".
4. Read, but do not change, the settings at the upper left (**DENOISING OPTIONS**):
   - **Confounds:** White Matter and CSF (signal from tissue that has no neurons firing, used as a measure of noise), realignment (head motion), scrubbing (the outlier volumes) and Effect of rest. The number in parentheses after each is how many noise signals it contributes.
   - **Band-pass:** `[0.008 0.09]` Hz. Only slow fluctuations in this range are kept, which is where resting-state connectivity is strongest.
5. Look at **PREVIEW EFFECT OF DENOISING** at the right. For the subject selected in the **Subjects** list, the top plot shows the distribution of connectivity values between many pairs of points in the brain, labeled **original** and **after denoising**.

![Screenshot of CONN's Denoising and Quality Control tab. At the upper left are the denoising options, with the list of confounds and the band-pass filter. At the lower left are three quality control scores. At the right, the preview shows two overlapping distributions of connectivity values: the original one, wide and centered near 0.28, and the one after denoising, narrower and centered near 0.02. Below it are plots of the BOLD signal over time before and after denoising.](images/m9-conn-denoising.jpg)

*From the finished test project, Subject 1.*

**What to look for.** Before denoising ("original"), the distribution is wide and pushed toward positive values: nearly everything appears connected to everything else, which is the signature of shared noise. After denoising it should be narrower and centered close to zero. In the picture the center moves from 0.28 to 0.02. Click through several subjects in the Subjects list. A subject whose "after denoising" distribution is still wide or lopsided is one to be cautious about.

The **QUALITY CONTROL** panel at the lower left gives three summary scores from 0 to 100 for the whole dataset (data validity, data quality and data sensitivity), each with a check mark or a cross. You are not graded on these scores. A cross is a prompt to look at your quality plots and your motion covariates again, not a sign that you did something wrong.

6. Click **Apply and Continue** (lower right), keep all subjects, choose distributed processing again, and click **Start**.

## Step 7: First-level analysis

"First-level" means within one person: for each participant, CONN computes how strongly each region's signal goes with every other region (ROI-to-ROI) and with every voxel in the brain (seed-to-voxel).

1. Click the **ANALYSES (1st-level)** tab.
2. CONN has set up one analysis, named `SBC_01`. Its **Analysis type** reads "functional connectivity (weighted GLM)" and "ROI-to-ROI and Seed-to-Voxel", and its output is a correlation. Keep it as it is.
3. To preview one person's map, click a seed in the **Seeds** list. The list is long and starts with the `atlas` regions; click any line in it and press the `n` key to jump to the first `networks` region, `networks.DefaultMode.MPFC` (the medial prefrontal part of the default mode network).
4. Click **Apply and Continue** (lower right), keep all subjects, choose distributed processing, and click **Start**.

![Screenshot of CONN's first-level analyses tab. The analysis SBC_01 is listed at the left. The middle shows its name, its type (functional connectivity, ROI-to-ROI and Seed-to-Voxel), its options and the list of seeds. The right shows one subject's connectivity map for the selected seed.](images/m9-conn-firstlevel.jpg)

**You are done when** the **RESULTS (2nd-level)** tab can be opened.

## Step 8: Second-level results

"Second-level" means across people. Here you ask a question about the group.

Click the **RESULTS (2nd-level)** tab. Three lists across the window define the question, and a preview at the right shows the answer.

![Screenshot of CONN's second-level results tab. Under the heading GROUP ANALYSES are the three lists: Subject effects with AllSubjects selected, Conditions with rest selected, and Seeds/Sources with a default mode network region selected. At the right is a preview of the group map on one brain slice, with warm colors in the middle front and middle back of the brain, and the Display Results button below it.](images/m9-conn-results.jpg)

*From the finished test project (20 participants), seed `networks.DefaultMode.MPFC`.*

| List | What it means | What to choose first |
| --- | --- | --- |
| **Subject effects** | Which second-level covariates define the question | `AllSubjects` |
| **Conditions** | Which condition | `rest` |
| **Seeds/Sources** | Which region's connectivity | `networks.DefaultMode.MPFC` |

When more than one subject effect is selected, a **Between-subjects contrast** box appears under that list: one number for each effect you selected.

### A first result: one network, all participants

1. The blue box near the top should read `SBC_01 (Seed-to-Voxel)`.
2. Click `AllSubjects`, then `rest`. In **Seeds/Sources**, click any line and press the `n` key to jump to `networks.DefaultMode.MPFC`. Under the blue box CONN restates the question: "What is the average connectivity across all subjects?"
3. The first time you choose a combination, the right side says "Results not computed yet". Click **Compute Results**. After a short wait a new window, the **results explorer**, opens by itself. (For a combination that has already been computed, the button reads **Display Results** and opens the same window.)
4. At the top of the results explorer are the thresholds. Keep the defaults and write them down for your caption:
   - **voxel threshold:** p < 0.001 p-uncorrected. A voxel must pass this to count at all.
   - **cluster threshold:** p < 0.05 cluster-size p-FDR corrected. A group of neighboring voxels must be large enough to pass this to be shown. This is the correction for the many thousands of voxels tested.
5. Read the picture. **Red** marks places whose activity goes up and down *with* the seed (positive connectivity). **Blue** marks places that go the opposite way (negative connectivity). The table at the bottom lists each cluster with its MNI coordinates (x, y, z), its size in voxels, and its p values.
6. Use the buttons under **Display&Print** to see the result on slices or on a brain surface, whichever shows it best.
7. Take a screenshot with your own computer's screenshot tool (on Windows, Windows key + Shift + S; on a Mac, Command + Shift + 4). The CONN window is inside your browser, so this captures it like any other web page.

![Screenshot of CONN's results explorer. A line at the top gives the thresholds: cluster threshold p less than 0.05 cluster-size p-FDR corrected, voxel threshold p less than 0.001 p-uncorrected. Three views of a brain show red and blue regions. At the right are the Display and Print buttons. A table at the bottom lists clusters with their coordinates, size and p values.](images/m9-conn-results-explorer.jpg)

**What to expect.** With a default mode seed you should see positive connectivity with the other parts of the default mode network (the posterior cingulate and precuneus in the middle of the back of the brain, and the left and right angular gyri at the sides) and negative connectivity with regions involved in attention to the outside world. If your map looks like that, your processing worked.

### A group comparison

1. In **Subject effects**, click `Control`, then hold Ctrl (Command on a Mac) and click `Patient`, so both are highlighted.
2. In **Between-subjects contrast**, type `1 -1`. In words: **where is connectivity with the seed stronger in controls than in patients?** (`-1 1` asks the opposite.)
3. Click **Compute Results**.

With seven people in each group, it is quite possible that nothing passes the thresholds. **That is a result, not a mistake.** Say so in your caption, or submit the all-participants result instead.

### An ROI-to-ROI result instead of a map

The blue box near the top of the RESULTS (2nd-level) tab shows which analysis is displayed. Click it and choose the ROI-to-ROI version of `SBC_01`. Choose your subject effects as before, select the regions you want in **Seeds/Sources** (for example, all four `networks.DefaultMode` regions), and compute the result. It is drawn as a ring of regions joined by lines: **red lines** are significant positive connections and **blue lines** are significant negative ones.

<!-- INSTRUCTOR: switching to ROI-to-ROI was not exercised in the check on 2026-12-24; this paragraph is from the documentation. -->

## Step 9: One more analysis of your own

After Step 8 you have what you need for the homework. I encourage you to try one more question that is not spelled out above. All of these use the same project and need no reprocessing:

- **A different network:** choose `networks.Salience.ACC` or `networks.DorsalAttention.FEF (L)` as the seed and compare its map with the default mode map.
- **Age:** select `AllSubjects` and `Age` together and type the contrast `0 1`. In words: where does connectivity with the seed go up or down with age?
- **Motion as a nuisance covariate:** select `Control`, `Patient` and `QC_MeanMotion` together with the contrast `1 -1 0`. This is the group comparison again, with differences in movement accounted for.

## If something goes wrong

- **A tab cannot be opened.** The stage before it has not been run, or its jobs have not finished. Check **Tools**, then **HPC settings**, then **Active/pending jobs**, or `squeue -u $USER` in a Terminal.
- **Do not type `spm` in MATLAB while CONN is open.** Starting SPM closes the CONN window. If that happens, CONN saves an "autorecovery" copy of the project in your home folder; ignore it, type `conn` again, and open your own project with **Project**, then **Open**.
- **Jobs sit in the queue for a long time.** `PD` in the `ST` column of `squeue` means waiting. That is normal when many classmates submit at once. Do not submit again.
- **MATLAB closed or your session ran out of time.** Nothing is lost if the jobs were already submitted. Start MATLAB and CONN again and use **Project**, then **Open**.
- **A job failed.** Open **Tools**, then **HPC settings**, then **Active/pending jobs** (or **Job history**), select the failed job and look at its log. Send the last lines to the instructor. Do not rerun the whole stage for all subjects.
- **The import message does not say 14.** See the note at the end of "Functional" in Step 3.
- **CONN cannot find the images after you moved or renamed a folder.** Put the folder back where it was. A CONN project stores the full path of every file.

## Help and background

- CONN tutorials from the development team: [https://web.conn-toolbox.org/tutorials](https://web.conn-toolbox.org/tutorials)
- A brief CONN manual, worth knowing about if you have questions (not required for the homework): [https://web.conn-toolbox.org/resources/manual](https://web.conn-toolbox.org/resources/manual)
- The [full CONN manual](https://web.conn-toolbox.org/resources/conn-documentation/manual), useful if you use CONN for research.
- If you get stuck, I strongly recommend Andy's Brain Book. It is written text with real screenshots of every CONN stage. It is not specific to our homework data, but it will help you troubleshoot: [https://andysbrainbook.readthedocs.io/en/latest/FunctionalConnectivity/CONN_Overview.html](https://andysbrainbook.readthedocs.io/en/latest/FunctionalConnectivity/CONN_Overview.html)

## Optional videos

You do not need any of these. They were recorded in earlier years, so the paths, the number of participants and some settings differ from this page. Where a video and this page disagree, follow this page.

- Walk-through of preprocessing and one analysis: [https://youtu.be/9COgcaLBsok](https://youtu.be/9COgcaLBsok)
- Adding the HPC Slurm profile: [https://youtu.be/JREsfLO3ukI](https://youtu.be/JREsfLO3ukI)
- Earlier overview: [https://youtu.be/-AYM2jnyUjg](https://youtu.be/-AYM2jnyUjg)
- Displaying ROI-to-ROI results (the first part also shows setting up covariates): [https://youtu.be/5RRopVj4TIU](https://youtu.be/5RRopVj4TIU)
- Displaying seed-to-voxel results: [https://youtu.be/jor2rQx85Sk](https://youtu.be/jor2rQx85Sk)
- Running CONN on HiPerGator: [https://youtu.be/nTsJfkzxxT4](https://youtu.be/nTsJfkzxxT4)
- Running simple second-level analyses and displaying the results: [https://youtu.be/iI9UZoyn318](https://youtu.be/iI9UZoyn318)

## Check your understanding

1. After denoising, what should the distribution of connectivity values look like, and what did it look like before?
2. Which participant moved most? Would you exclude them, and by what rule?
3. For your seed, name one region with positive and one with negative connectivity. What is the usual name for the network your seed belongs to?

## What you do
Using a set of provided subjects with fMRI data, process the data through and including the second-level analysis stage using CONN. Covariates are provided for you to input.

## What you turn in
A screenshot of a second-level analysis. You do not need to have any covariates, although I recommend you have at least one. You can submit a picture of either a seed-to-voxel result or an ROI-to-ROI result; Step 8 describes both.

Add a caption that states: the seed or regions, the contrast or covariate tested, the number of participants, and the threshold and correction shown in the CONN results window.

**Understanding check (part of this assignment).** Also complete the **Module 9 understanding check** in Canvas by the same due date. It has five multiple-choice questions on the main ideas of this page and two short answers about your own results, so do it after your second-level result is on screen. Keep this page open while you answer, along with your CONN quality plots and the figure you are submitting. The "Check your understanding" questions on this page are practice for it.
