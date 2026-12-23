> **Storage:** Export statistics directly from your existing Module3 FreeSurfer directory, with output tables in your own working folder. Keep one copy of the group tutorial inputs for all your models. See [Managing course storage](Managing-course-storage).

# Exporting FreeSurfer stats/metrics

Walk-through video here (most of this is repeated in the Zoom link below, if you prefer). I recommend watching this and then skipping the first part of the Zoom meeting.

[https://youtu.be/nqWz6PY7XrQ](https://youtu.be/nqWz6PY7XrQ)


### What to export

Export measurements for **both subjects you processed in Module3**, including both hemispheres for each subject. Set `SUBJECTS_DIR` to the directory containing their FreeSurfer subject folders.

Look in each subject's `stats` directory. For this assignment, export:

| Source file | Measurements to include | Units |
| --- | --- | --- |
| `aseg.stats` | Regional segmentation volumes | mm³ |
| `lh.aparc.stats` | Mean cortical thickness for each left-hemisphere region | mm |
| `rh.aparc.stats` | Mean cortical thickness for each right-hemisphere region | mm |

Use the standard `aparc` parcellation consistently for both subjects and hemispheres. Include all regions in these exports, not just a few selected structures. Retain any summary measures included by the export tools and identify them clearly in your column names.

### Work out the export commands

Use the video and the documentation for [asegstats2table](https://surfer.nmr.mgh.harvard.edu/fswiki/asegstats2table) and [aparcstats2table](https://surfer.nmr.mgh.harvard.edu/fswiki/aparcstats2table) to decide how to specify the subjects, measurement, hemisphere, output filename, and delimiter. The commands' `--help` output is also useful. Check the measurement option carefully: `aparcstats2table` exports surface area by default, while this assignment asks for thickness.

Working out the exact commands is a deliberate part of this assignment: reading a tool's help text and choosing its options is a skill you will use constantly. To get started, in a terminal on a compute node:

```bash
module load freesurfer/7.4.1
export SUBJECTS_DIR=/blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer
asegstats2table --help
aparcstats2table --help
```

Write your output tables to your own working folder (for example a `Module5` folder), not into the FreeSurfer subject directories.

Three things the exports do that you will need to handle when you combine them:

- The first column of each export has a tool-specific header (`Measure:volume` for the aseg table, `lh.aparc.thickness` or `rh.aparc.thickness` for the others). Rename it `subject_id` in all three.
- The two aparc tables each end with the summary columns `BrainSegVolNotVent` and `eTIV`. The aseg table also contains `BrainSegVolNotVent`, and reports the same intracranial volume under the name `EstimatedTotalIntraCranialVol`. Keep **one** copy of each in your combined table.
- Region names repeat between hemispheres only after you remove the `lh_`/`rh_` prefix, so keep the prefixes.

You will initially have separate exports for aseg, left aparc, and right aparc. Combine them using the subject ID to match records. Do not assume that the subjects appear in the same row order in every file. You can use a spreadsheet or another tool to combine the tables.

### Organize the file for a database

Submit one rectangular table in an Excel workbook (`.xlsx`) or a comma-separated file (`.csv`). Use **one row per subject and one column per measurement**, with a single header row. Your table should have two subject rows. This layout should allow someone to import the file and join it to another table using the subject ID without rearranging the data.

- Put `subject_id` in the first column. Use the exact FreeSurfer subject folder names, keep them as text, and include each subject once.
- Give every measurement a unique, descriptive column name. Include the source or atlas, region, hemisphere where applicable, measurement, and units. Use a consistent convention with letters, numbers, and underscores. For example, `aseg_left_hippocampus_volume_mm3` and `aparc_lh_bankssts_thickness_mm` identify different measurements. Keep the corresponding right-hemisphere measurement in its own column.
- Keep measurement cells numeric. Put units in column names, not in the cells. Preserve the exported precision rather than rounding values for presentation.
- Use one data worksheet if submitting Excel. Avoid merged cells, title rows above the headers, blank separator rows, totals rows, and information conveyed only by color. Keep both subjects and all three sets of measurements in the same table.
- Investigate missing values before submitting. Do not replace them with zero or silently drop a subject. If a value remains unavailable, leave the cell blank and explain it in your submission comment. A zero actually reported by FreeSurfer is different from a missing value.

Here is a small example of the layout. **The subject IDs and values are made up**, and only three measurement columns are shown. Your submission should contain your own subject IDs and the full set of required measurements.

| subject_id | aseg_left_hippocampus_volume_mm3 | aparc_lh_parsorbitalis_thickness_mm | aparc_rh_parsorbitalis_thickness_mm |
| --- | --- | --- | --- |
| sub-example01 | 3824.6 | 2.431 | 2.508 |
| sub-example02 | 4107.2 | 2.617 | 2.562 |

A `.csv` file must actually use commas between fields; changing a tab-delimited file's extension does not convert it. Reopen the final file to check that columns are separated correctly and subject IDs have been preserved.

### Check your table

Before submitting, confirm that both subjects have aseg volumes and left and right aparc thickness values, and that there are no duplicate IDs or column names. For each subject, compare a few values from each export with the original `.stats` files. Check the region, hemisphere, measurement, and units as well as the number. A table can look tidy even when values have been matched to the wrong subject.

# Group Analysis

<!-- INSTRUCTOR: this Zoom link may expire or require sign-in; consider hosting the recording with the other videos. -->
A previous recorded class Zoom recording (watch at 1.5 speed) will provide an overview of FreeSurfer stats exporting and what a GLM is: [https://ufl.zoom.us/rec/share/Sj4uL2Vl9dtC5S7alkZj6sfRJGdRnSVZsO7KfUBWm_5H64hmxaoU1NIhgUTsvfG3.LUeIv6Wuzs9hQ3BW](https://ufl.zoom.us/rec/share/Sj4uL2Vl9dtC5S7alkZj6sfRJGdRnSVZsO7KfUBWm_5H64hmxaoU1NIhgUTsvfG3.LUeIv6Wuzs9hQ3BW)

Follow along with the tutorial to learn how to perform a group analysis (first 26 minutes or so): [https://youtu.be/pEwirpN_3-Q?si=KNm83ogdXEiZWk4G](https://youtu.be/pEwirpN_3-Q?si=KNm83ogdXEiZWk4G)

Link to the tutorial that I follow in the above video: https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/GroupAnalysis 

Below are the steps I use in the video (with some modifications to match the 2026 class data structure).

### Steps to run through the FreeSurfer GLM tutorial in a HiPerGator Desktop session.

**Some of the paths and will be different from year to year. Make sure the paths match where the data are this year and where your directory is.**

I recommend running this in a HiPerGator Desktop session, because you will view results in Freeview. In Open OnDemand choose **Interactive Apps**, then **HiPerGator Desktop**; request 2 cores, 8 GB of memory and 3 hours with the class account, then open a terminal from the Applications menu. See [Getting a compute session on HiPerGator](Getting-a-compute-session-on-HiPerGator).

Extract the shared `tutorial_data_glm.tar.gz` archive directly into your Module5 folder using the commands below.

```bash
bash <<'BASH'
set -euo pipefail
archive=/blue/psb4353c/share/data/Module5/tutorial_data_glm.tar.gz
base=/blue/psb4353c/share/students/$USER/Module5
test -r "$archive" || { echo "STOP: Cannot read $archive. Contact the instructor."; exit 1; }
if [ -e "$base" ] || [ -L "$base" ]; then
    echo "STOP: $base already exists. Reuse your extracted tutorial."
    exit 1
fi
mkdir -p "$(dirname "$base")"
mkdir "$base"
tar -xzf "$archive" -C "$base"
subjects="$base/tutorial_data_20190918_1558/buckner_data/tutorial_subjs/group_analysis_tutorial"
for input in \
    glm/lh.gender_age.thickness.10.mgh \
    glm/gender_age.fsgd \
    glm/lh-Avg-thickness-age-Cor.mtx \
    fsaverage/surf/lh.white \
    fsaverage/surf/lh.white.avg.area.mgh \
    fsaverage/surf/lh.inflated \
    fsaverage/surf/lh.curv \
    fsaverage/label/lh.cortex.label \
    fsaverage/label/lh.aparc.annot \
    fsaverage/mri/transforms/talairach.xfm
do
    test -r "$subjects/$input" || {
        echo "STOP: Missing $input. Contact the instructor; do not extract again."
        exit 1
    }
done
BASH
```

Keep the extracted folders together so FreeSurfer can find the required surfaces.

Enter the extracted group-analysis folder (update this path if you already used another location):

```bash
cd "/blue/psb4353c/share/students/$USER/Module5/tutorial_data_20190918_1558/buckner_data/tutorial_subjs/group_analysis_tutorial"
```

Then run these four commands:

```bash
# Make FreeSurfer 7.4.1 available to use
module load freesurfer/7.4.1

# Set FreeSurfer's subjects directory to your current location
export SUBJECTS_DIR=$PWD

# Check that SUBJECTS_DIR really is where you think you are
echo $SUBJECTS_DIR

# Go into the glm directory and list its contents (&& runs ls only if cd succeeded)
cd glm && ls
```

### Preprocessing for the analysis has already been done.

The file `lh.gender_age.thickness.10.mgh` already contains the 40 subjects' left-hemisphere thickness data mapped to `fsaverage` and smoothed at 10 mm FWHM. **Skip the `mris_preproc` and `mri_surf2surf` steps shown in the video or the full FreeSurfer tutorial.** Start with `mri_glmfit` below; it will create your analysis results.

### What the model is asking

A general linear model is a linear regression. FreeSurfer runs one at **every point (vertex) on the cortical surface**, about 160,000 of them per hemisphere, and makes a map of the results. Two small text files describe the model. Look at both before you run anything:

```bash
cat gender_age.fsgd
cat lh-Avg-thickness-age-Cor.mtx
```

**The FSGD file** (FreeSurfer Group Descriptor) lists who is in the study. Its layout is:

```text
GroupDescriptorFile 1
Title MyStudy
Class Group1
Class Group2
Variables Age
Input subject01 Group1 23
Input subject02 Group2 31
...
```

- Each `Class` line names a group. In the tutorial file the two classes are the two sexes.
- The names after `Variables` are continuous measures. Here there is one: age.
- Each `Input` line gives one subject, the class it belongs to, and its value for each variable. **The order of the `Input` lines must match the order of the subjects in the thickness file.**

**The design.** The `dods` at the end of the `--fsgd` option below means "different offset, different slope": each class gets its own intercept and its own slope. With two classes and one variable that makes four numbers to estimate at every vertex, in this order:

| 1 | 2 | 3 | 4 |
| --- | --- | --- | --- |
| Class 1 intercept | Class 2 intercept | Class 1 slope for the variable | Class 2 slope for the variable |

Classes are numbered in the order their `Class` lines appear in the FSGD file.

**The contrast file** holds one number for each of those four, and defines the question:

- `0 0 0.5 0.5` (the tutorial's file) averages the two slopes and asks whether that average differs from zero. In words: **does thickness change with age, averaged over the two sexes?**
- `1 -1 0 0` would ask whether the two classes differ in intercept.
- `0 0 1 -1` would ask whether the two slopes differ.

### This next command runs the model

```
mri_glmfit \
--y lh.gender_age.thickness.10.mgh \
--fsgd gender_age.fsgd dods \
--C lh-Avg-thickness-age-Cor.mtx \
--surf fsaverage lh \
--cortex \
--glmdir lh.gender_age.glmdir
```

### View the analysis results
```
freeview -f $SUBJECTS_DIR/fsaverage/surf/lh.inflated:annot=aparc.annot:annot_outline=1:overlay=lh.gender_age.glmdir/lh-Avg-thickness-age-Cor/sig.mgh:overlay_threshold=4,5 -viewport 3d -layout 1
```

### How to read the map

The file `sig.mgh` does not hold p values directly. Each vertex holds **−log10(p)**, with a sign that shows the direction of the effect:

| Value in `sig.mgh` | Meaning |
| --- | --- |
| 1.3 | p < 0.05 |
| 2 | p < 0.01 |
| 3 | p < 0.001 |
| 4 | p < 0.0001 |

- **Color is direction.** With the default colors, red and yellow mean the contrast is positive (thickness goes up with age) and blue means it is negative (thickness goes down with age).
- **`overlay_threshold=4,5`** shows only vertices with a value of at least 4 (p < 0.0001) and uses the brightest color at 5 and above. This is the threshold the FreeSurfer tutorial uses. To try another, change the two numbers in the command, or use the threshold controls in Freeview's overlay panel.
- **These p values are not corrected for multiple comparisons.** With about 160,000 tests, roughly 8,000 vertices would pass p < 0.05 by chance alone if nothing real were going on. The full FreeSurfer tutorial goes on to a cluster-wise correction step, which a published analysis would need. We stop before that step in this assignment, so treat what you see as exploratory.
# Stats and Group Cortex GLM Assignment
1. Export aseg regional volumes and left and right aparc mean cortical thickness for both Module3 subjects. Combine the exports into one Excel or CSV table following the [export and formatting guidance above](#exporting-freesurfer-statsmetrics).

If your Module3 processing did not complete or the required statistics files are missing, contact me so I can help or provide data.

2. For the group analysis, your assignment will be to use the tutorial data to run an analysis on the left hemisphere. Create an FSGD file and contrasts for a thickness study. An example is in the tutorial dataset (called gender_age.fsgd) but you will create a new analysis by changing Age to some other continuous variable and modifying the values. An example is if you wanted to assess if there was a relationship between running speed and cortical thickness. You can be creative. You can create a copy of the .fsgd file and modify and rename it. You will also create a copy and rename the contrasts file (lh-Avg-thickness-age-Cor.mtx). You are welcome to modify this as appropriate.

**What to expect.** Your new variable is invented, so it has no real relationship with thickness. A correct analysis should therefore show little or nothing at the tutorial's threshold of 4. View your result at thresholds 1.3, 2 and 4 and note how many patches appear at each. Patches that show up only at the lenient thresholds are what chance looks like on a brain map; they are not findings. An almost empty map at threshold 4 is the right answer, not a failed assignment.

**If you edit the files on Windows,** upload them and run `dos2unix yourfile.fsgd` (as in Module 3) before using them, or `mri_glmfit` will stop with a confusing error.

Reuse the tutorial data you set up above. Copy only the small FSGD and contrast text files when creating your new analysis, and choose a distinct `--glmdir` for the new model. Both models can read the same thickness images and surfaces. Keep the same 40 subjects in the same order in your new FSGD file so its rows still match the frames in the prepared thickness file.

For this part of the assignment, you can refer to this tutorial video (start at about 26 minutes):
[https://youtu.be/pEwirpN_3-Q?si=KNm83ogdXEiZWk4G](https://youtu.be/pEwirpN_3-Q?si=KNm83ogdXEiZWk4G)

## Check your understanding

1. In the age analysis, is thickness higher or lower with age in the colored regions? How can you tell from the color?
2. About how many vertices would pass p < 0.05 by chance alone in one hemisphere?
3. Your invented variable produced some colored patches at a threshold of 1.3. What would you need to do before believing them?

## What you submit

1. One Excel (`.xlsx`) or CSV (`.csv`) file containing a single table with one row per Module3 subject and clearly labeled columns for aseg volumes and left and right aparc mean cortical thickness. Follow the formatting and checks above.
2. The new fsgd file (sample one in buckner_data/tutorial_subjs/group_analysis_tutorial/glm/)
3. The new contrasts file (sample one in the same location as above)
4. Two screenshots of the results displayed in Freeview. In your submission comment, state the threshold shown in each.

**Understanding check (part of this assignment).** Also complete the **Module 5 understanding check** in Canvas by the same due date. It has five multiple-choice questions on the main ideas of this page and two short answers about your own results, so do it after your own analysis has run. Keep this page open while you answer, along with your FSGD file, your contrast file and your map in Freeview, which you will need to view at thresholds 1.3, 2 and 4. The "Check your understanding" questions on this page are practice for it.
