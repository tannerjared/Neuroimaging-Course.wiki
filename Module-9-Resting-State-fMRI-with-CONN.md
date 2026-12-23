# Module 9: Resting-State fMRI with CONN

## What this module is

In this module you take resting-state fMRI scans from a small set of participants, clean them, measure how strongly brain regions' activity rises and falls together (functional connectivity), and test a group-level question. The work spans the three CONN weeks.

[CONN](https://web.conn-toolbox.org/) is a MATLAB toolbox for functional connectivity analysis. It uses SPM, one of the most influential fMRI software packages, for parts of preprocessing, and adds its own denoising, connectivity measures and group statistics.

In this assignment CONN does the preprocessing itself. fMRIPrep, which you will see mentioned in papers and in the syllabus, is a separate preprocessing pipeline whose output CONN can also read; we discuss it in class but do not run it here.

**Due:** with the other Block 2 assignments (see the syllabus for the date).

## The stages, and how you know each one worked

This assignment will take multiple hours to finish, although you do not need to be at the computer for much of that. The walk-through video shows every click; this table is the map.

| Stage | Where in CONN | What you do | You are done when |
| --- | --- | --- | --- |
| 1. Setup | **Setup** tab | Enter the number of subjects and each subject's repetition time (see the box below); point CONN to each subject's structural and functional images; keep the default regions of interest; add the second-level covariates | Every subject shows a structural and a functional image, and the covariate has one value per subject |
| 2. Preprocessing | **Preprocessing** button, lower left of Setup | Run the default preprocessing pipeline for volume-based analyses (direct normalization to MNI space) | The job finishes without errors and the functional images overlay correctly on the structural image in the quality plots |
| 3. Quality check | Quality assurance plots | Look at registration and motion for each subject | You can say which subject moved most and whether you would keep them |
| 4. Denoising | **Denoising** tab | Keep the default confounds and band-pass filter; click **Done** | The histogram of connectivity values after denoising is narrower and centered near zero compared with before |
| 5. First-level | **first-level Analysis** tab | Keep the default seed-to-voxel and ROI-to-ROI analyses; click **Done** | Each subject has a connectivity map for the seed you choose |
| 6. Second-level | **second-level Results** tab | Choose the subject effect or covariate, the condition and the seed; view results | You have a thresholded group map or ROI-to-ROI figure to screenshot |

<!-- INSTRUCTOR: the stage descriptions above are a generic CONN outline written without access to the class dataset or video. Adjust any stage whose settings differ for this assignment. -->

## Set up one CONN workspace

Use one writable `Module9` folder in your student directory: `/blue/psb4353c/share/students/$USER/Module9`.

### The class dataset

- **Shared data:** `/blue/psb4353c/share/data/Module9/rsfMRI_dataset.zip`
- **What is inside:** a folder named `rsfMRI_Class` with 20 participants: 10 controls (IDs starting `sub-CON`) and 10 patients with a brain tumor, scanned before surgery (IDs starting `sub-PAT`). Each has one T1-weighted image in `ses-preop/anat` and one resting-state image in `ses-preop/func`.
- **Subjects to use:** all 20, unless the instructor assigns you a smaller set.
- **Covariates:** `rsfMRI_Class/participants.tsv`. It has one row per participant, in the same order as the folders, with age, sex and other measures. Group (control or patient) comes from the ID.

<!-- INSTRUCTOR: the dataset facts above were read from rsfMRI_dataset.zip in the class data folder. If you assign a subset, list the IDs here. -->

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

**Check:** the last command lists 20 folders whose names start with `sub-`, plus `participants.tsv`, an empty `derivatives` folder and a few small text files.

> **Repetition time is not the same for everyone.** In `participants.tsv`, the column `fmri TR` gives each participant's repetition time in milliseconds: 2100 for some and 2400 for others. CONN asks for it in **seconds** (2.1 or 2.4). In **Setup → Basic**, enter one value per subject, in subject order, instead of a single number.

<!-- INSTRUCTOR: the two repetition times come from the "fmri TR" column of participants.tsv (2100 for sub-CON01 to 04 and sub-PAT01 to 08; 2400 for the rest). I could not check them against the image files or watch the video, so please confirm the values, check that the video handles this, and confirm that the Repetition Time field in your CONN version accepts one value per subject. -->

Do not copy preprocessed data, another student's project, or the entire course directory.

Use the shared SPM/CONN installations rather than copying software into Module9. Save your CONN project in your own Module9 directory. When returning to the assignment, open that project; do not start another full project or repeat completed preprocessing. Use the same project's second-level tools for additional analyses.

Keep both the project `.mat` file and its associated data/results folders through grading. A project file alone is not a backup of the images it refers to. Do not move those folders, remove intermediates during processing, or delete files to save space without checking their role with the instructor. See [Managing course storage](Managing-course-storage).

## Start MATLAB and CONN

1. In Open OnDemand, go to **Interactive Apps** and select **MATLAB**. Use the class account and the same MATLAB version as in Module 7. Request 4 cores, 16 GB of memory, and as many hours as you plan to work in one sitting (up to 4). The heavy preprocessing does not run in this session: CONN sends it to the cluster as separate jobs (see the Slurm profile below).

<!-- INSTRUCTOR: 4 cores and 16 GB is my suggestion for running the CONN window while jobs go to Slurm. Change it to what you used. -->
2. When MATLAB has finished starting, type these lines in the Command Window:

```matlab
addpath('/blue/psb4353c/share/data/neurotools/spm12')
addpath('/blue/psb4353c/share/data/neurotools/conn')
cd(fullfile('/blue/psb4353c/share/students', getenv('USER'), 'Module9'))
conn
```

MATLAB does not expand `$USER` in a path you type into a file-selection window. Use your actual Gatorlink ID there.

## Walk-through video

This video walks you through preprocessing data and running an analysis. It is not pre-scripted but gives an overview of the entire process. Where its paths differ from this page, use this page.

[https://youtu.be/9COgcaLBsok](https://youtu.be/9COgcaLBsok)

After going through the video, you should be done with the homework, other than taking a screenshot of some results. There are other analyses you can do, and I encourage you to figure out one additional analysis I did not demonstrate. This might require creating a different second-level covariate.

## Running preprocessing on the cluster: the HPC Slurm profile

CONN can send its processing to HiPerGator as batch jobs. For that it needs a profile. If you are missing the HPC Slurm profile in CONN, follow these instructions to add one (they are slightly dated but should work):
[https://youtu.be/JREsfLO3ukI](https://youtu.be/JREsfLO3ukI)

There might already be a profile called something like "Slurm distributed processing". You can select it, edit it to match the table below, and set it as the default.

Type the text in the right-hand column into the field named on the left.

| Field in CONN | Type exactly this |
| --- | --- |
| Profile name | `HPC Slurm` |
| Command used to submit a job | `sbatch --job-name=JOBLABEL --error=STDERR --output=STDOUT OPTS SCRIPT` |
| Command used to delete a submitted job (optional) | `scancel JOBID` |
| Command used to check the status of a submitted job (optional) | `squeue --jobs=JOBID` |
| Additional submit settings (optional) | set to `in-file`, with the four lines in the box below |

<!-- INSTRUCTOR: the original page listed "in-file" on its own line under this field. Confirm whether students select it or type it, and adjust the row above. -->

```text
#SBATCH --time=20:00:00
#SBATCH --mem=8gb
#SBATCH --account=psb4353c
#SBATCH --qos=psb4353c-b
```

When you add this, **check the box to make it the default profile**. If you'd like, also check **Check job status automatically**.

## Help and background

- CONN tutorials from the development team: [https://web.conn-toolbox.org/tutorials](https://web.conn-toolbox.org/tutorials)
- A brief CONN manual, worth knowing about if you have questions (not required for the homework): [https://web.conn-toolbox.org/resources/manual](https://web.conn-toolbox.org/resources/manual)
- The [full CONN manual](https://web.conn-toolbox.org/resources/conn-documentation/manual), useful if you use CONN for research.
- If you get stuck, I strongly recommend Andy's Brain Book. It is not specific to our homework data, but it will help you troubleshoot: [https://andysbrainbook.readthedocs.io/en/latest/FunctionalConnectivity/CONN_Overview.html](https://andysbrainbook.readthedocs.io/en/latest/FunctionalConnectivity/CONN_Overview.html)

## Optional videos from past years

These cover the same ground with other data and do not have to be viewed.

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
A screenshot of a second-level analysis. You do not need to have any covariates, although I recommend you have at least one. You can submit a picture of either a seed-to-voxel result (shown in the video) or an ROI-to-ROI result (shown with a different dataset in one of the optional videos).

Add a caption that states: the seed or regions, the contrast or covariate tested, the number of participants, and the threshold and correction shown in the CONN results window.

**Understanding check (part of this assignment).** Also complete the **Module 9 understanding check** in Canvas by the same due date. It has five multiple-choice questions on the main ideas of this page and two short answers about your own results, so do it after your second-level result is on screen. Keep this page open while you answer, along with your CONN quality plots and the figure you are submitting. The "Check your understanding" questions on this page are practice for it.
