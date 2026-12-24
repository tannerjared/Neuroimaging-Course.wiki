> **Storage:** Export statistics directly from your existing Module3 FreeSurfer directory, with output tables in your own working folder. Keep one copy of the group tutorial inputs for all your models. See [Managing course storage](Managing-course-storage).

**Everything you need is written on this page.** The optional videos are listed at the end.

This module has two parts. In the first you collect the measurements FreeSurfer made for your two Module 3 subjects into one table. In the second you run a group analysis across the whole cortical surface, using a prepared set of 40 subjects.

# Exporting FreeSurfer stats/metrics

### Where the numbers are

When `recon-all` finished in Module 3, it wrote a set of plain text tables for each subject in that subject's `stats` folder. Look at one before you export anything (press `q` to leave `less`):

```bash
cd /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer
ls sub-6303/stats
less sub-6303/stats/aseg.stats
less sub-6303/stats/lh.aparc.stats
```

Lines that start with `#` are notes and whole-brain summary values. Below them is a table with one row per structure. In `aseg.stats` the column `Volume_mm3` is the volume of each structure in the segmentation (hippocampus, thalamus, ventricles and so on). In `lh.aparc.stats` each row is one region of the left hemisphere's cortex, and the column `ThickAvg` is its average thickness.

Each subject has its own files, which is awkward for statistics. FreeSurfer has two commands that read these files for any number of subjects and write **one table with one row per subject**: `asegstats2table` for the `aseg` volumes and `aparcstats2table` for the cortical regions.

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

You will run three commands: `asegstats2table` once, and `aparcstats2table` twice (once for each hemisphere). Both read the subjects from the folder named in `SUBJECTS_DIR`. These are the options you need:

| Option | What it sets | Used by | If you leave it out |
| --- | --- | --- | --- |
| `--subjects` | The subject folder names, separated by spaces | both | The command stops; it is required |
| `--meas` | Which measurement to export | both | `asegstats2table` exports `volume`; `aparcstats2table` exports `area` |
| `--hemi` | The hemisphere, `lh` or `rh` | `aparcstats2table` only | The command stops; it is required |
| `--parc` | Which parcellation (atlas) of the cortex | `aparcstats2table` only | `aparc`, which is the one to use |
| `--tablefile` | The name of the output file | both | The command stops; it is required |
| `--delimiter` | What separates the columns: `tab`, `comma`, `space` or `semicolon` | both | `tab` |

Every command therefore has this shape, with your own choices in place of the words in capitals:

```text
COMMAND --subjects SUBJECT1 SUBJECT2 --meas MEASUREMENT --tablefile OUTPUT_FILE
```

Check the measurement option carefully: `aparcstats2table` exports surface area by default, while this assignment asks for **thickness**.

Working out the exact three commands from this table is a deliberate part of the assignment: reading a tool's options and choosing among them is a skill you will use constantly. The full list of options is in the documentation for [asegstats2table](https://surfer.nmr.mgh.harvard.edu/fswiki/asegstats2table) and [aparcstats2table](https://surfer.nmr.mgh.harvard.edu/fswiki/aparcstats2table), and each command prints the same information with `--help`. To get started, in a terminal on a compute node:

```bash
module load freesurfer/7.4.1
export SUBJECTS_DIR=/blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer
asegstats2table --help
aparcstats2table --help
```

Write your output tables to your own working folder, not into the FreeSurfer subject directories. If you have not yet made your `Module5` folder (the group analysis setup below creates it), write them to your `Module3` folder for now, for example with `--tablefile /blue/psb4353c/share/students/$USER/Module3/aseg_volume.tsv`.

**Check each export** as soon as you have made it. With the file name above:

```bash
head -n 3 /blue/psb4353c/share/students/$USER/Module3/aseg_volume.tsv | cut -c1-200
```

You should see a header line with structure names, then one line for each of your two subjects. If the command printed an error instead of writing a file, read the last line of the error: it usually names the option or the subject it could not understand. To open a table in Excel or Google Sheets, download it from the Open OnDemand **Files** view and import it as a tab-separated file.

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

### What a GLM is

GLM stands for **general linear model**. It is the family of statistics that includes the t-test, ANOVA and linear regression. All of them describe a measurement as a sum of parts:

```text
measurement = (number 1 x predictor 1) + (number 2 x predictor 2) + ... + what is left over
```

For example, "thickness = intercept + slope x age + error" is a regression line. Fitting the model means finding the numbers (FreeSurfer calls them **betas**) that make the leftover part as small as possible. A **contrast** then asks a question about those numbers, such as "is the slope different from zero?", and the answer is a p value.

In a group analysis of the cortex, the measurement is thickness at one point on the surface, and the same model is fitted separately at every point. The result is a map of p values over the whole cortex. The in-class activity [Age vs Thickness GLM Simulation](Age-vs-Thickness-GLM-Simulation) does one such regression by hand in a spreadsheet.

Before a surface group analysis can run, three things must have been done to every subject's thickness map: it is moved onto a shared average surface (`fsaverage`) so that point 1 means the same place in everyone; all subjects are stacked into one file; and the maps are smoothed. **For this assignment that preparation has already been done for you**, so you start at the model.

The steps below follow the FreeSurfer project's own [group analysis tutorial](https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/GroupAnalysis), adapted to the class data and to HiPerGator. You do not need to read that tutorial; it is linked for anyone who wants the full version, which also covers the preparation steps and correction for multiple comparisons.

### Steps to run through the FreeSurfer GLM tutorial in a HiPerGator Desktop session.

The paths below are for this year's class. If your Module5 folder is somewhere else, change them to match.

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

The file `lh.gender_age.thickness.10.mgh` already contains the 40 subjects' left-hemisphere thickness data mapped to `fsaverage` and smoothed at 10 mm FWHM. If you read the full FreeSurfer tutorial, **skip its `mris_preproc` and `mri_surf2surf` steps**; those are the preparation that is already done. Start with `mri_glmfit` below; it will create your analysis results.

### What the model is asking

A general linear model is a linear regression. FreeSurfer runs one at **every point (vertex) on the cortical surface**, about 160,000 of them per hemisphere, and makes a map of the results. Two small text files describe the model. Look at both before you run anything:

```bash
cat gender_age.fsgd
cat lh-Avg-thickness-age-Cor.mtx
```

**The FSGD file** (FreeSurfer Group Descriptor) lists who is in the study. The tutorial's file begins like this:

```text
GroupDescriptorFile 1
Title lh.gender_age.glmdir
MeasurementName thickness
Class genderFemale
Class genderMale
Variables age
Input 140 genderFemale 18.000000
...
```

- Each `Class` line names a group. Here the two classes are the two sexes: `genderFemale` is class 1 and `genderMale` is class 2.
- The names after `Variables` are continuous measures. Here there is one: `age`.
- Each `Input` line gives one subject (`140`), the class it belongs to, and its value for each variable (18 years). There are 40 `Input` lines. **Their order must match the order of the subjects in the thickness file.**

**The design.** The `dods` at the end of the `--fsgd` option below means "different offset, different slope": each class gets its own intercept and its own slope. With two classes and one variable that makes four numbers to estimate at every vertex, in this order:

| 1 | 2 | 3 | 4 |
| --- | --- | --- | --- |
| Class 1 intercept | Class 2 intercept | Class 1 slope for the variable | Class 2 slope for the variable |

Classes are numbered in the order their `Class` lines appear in the FSGD file.

![A scatter plot of cortical thickness against age for two groups, each with its own fitted line. Labels mark the four numbers the model estimates: an intercept and a slope for each group. A table under the plot shows three contrasts and the question each one asks.](images/m5-dods-model.png)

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

What each line means:

| Option | Meaning |
| --- | --- |
| `--y` | The data: the stacked, smoothed thickness maps of all 40 subjects |
| `--fsgd` | The FSGD file that describes the subjects, and the design type (`dods`) |
| `--C` | The contrast file. You can give `--C` more than once to test several contrasts in one run |
| `--surf fsaverage lh` | The data are on the left hemisphere of the average surface |
| `--cortex` | Analyze only points that are cortex (this leaves out the middle wall where the hemispheres join) |
| `--glmdir` | The name of the output folder to create |

The backslash at the end of each line means "the command continues on the next line". Paste all seven lines together. It takes less than a minute and prints many lines; it has worked if the last line is `mri_glmfit done` and this lists a file:

```bash
ls lh.gender_age.glmdir/lh-Avg-thickness-age-Cor/sig.mgh
```

`mri_glmfit` makes one output folder (`lh.gender_age.glmdir`) and, inside it, one folder for each contrast, named after the contrast file. The file `sig.mgh` in the contrast folder is the map of significance you will look at.

### View the analysis results
```
freeview -f $SUBJECTS_DIR/fsaverage/surf/lh.inflated:annot=aparc.annot:annot_outline=1:overlay=lh.gender_age.glmdir/lh-Avg-thickness-age-Cor/sig.mgh:overlay_threshold=4,5 -viewport 3d -layout 1
```

One long line, no spaces inside it. The parts between the colons mean: load the inflated left hemisphere of `fsaverage`; draw the outlines of the `aparc` regions on it (so you can name where a patch is); lay the significance map over it; show only values between the two threshold numbers. `-viewport 3d` opens the 3D view.

![Screenshot of Freeview showing the inflated left hemisphere of the average brain with the significance map laid over it. Large light-blue and dark-blue patches cover much of the surface. In the panel at the left, the surface lh.inflated is listed, and below it are the Overlay setting showing sig.mgh with its Configure and Remove buttons, and the Annotation setting showing aparc.annot.](images/m5-freeview-surface.jpg)

*The tutorial's age analysis at a threshold of 4, on HiPerGator. Blue means thickness goes down as age goes up.*

**Using Freeview for this module:**

- **Turn the brain:** hold the left mouse button and drag. **Zoom:** scroll. Look at both the outer (lateral) and the inner (medial) side before you decide what the map shows. **View**, then **Reset View** puts it back.
- **Read a value:** click a point on the surface. The information panel under the view shows the value of `sig.mgh` there and the name of the `aparc` region.
- **Change the threshold without closing Freeview:** in the panel at the left, under **Overlay**, click **Configure**. In the window that opens, set the lower and upper threshold values and apply them. The other way, which always works, is to close Freeview and run the command again with different numbers after `overlay_threshold=`.
- **Save a picture:** choose **File**, then **Save Screenshot**, and save a `.png` file in your Module5 folder. Download it from the Open OnDemand **Files** view. (A screenshot taken with your own computer works too.)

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

### Step by step: your own model

These steps use "running speed" as the invented variable and `speed` in the file names. Choose your own variable and names; whatever you choose, use the same names in every step.

1. **Go to the `glm` folder and load FreeSurfer**, if this is a new terminal:

   ```bash
   cd "/blue/psb4353c/share/students/$USER/Module5/tutorial_data_20190918_1558/buckner_data/tutorial_subjs/group_analysis_tutorial"
   module load freesurfer/7.4.1
   export SUBJECTS_DIR=$PWD
   cd glm
   ```

2. **Copy the two small text files** under new names:

   ```bash
   cp gender_age.fsgd gender_speed.fsgd
   cp lh-Avg-thickness-age-Cor.mtx lh-Avg-thickness-speed-Cor.mtx
   ```

3. **Edit your new FSGD file.** Open it with `nano gender_speed.fsgd` (as in Module 2: Ctrl+O then Enter saves, Ctrl+X leaves), or in the Open OnDemand **Files** view with **Edit**. Make exactly these changes:
   - on the `Variables` line, replace `age` with your variable's name, as one word with no spaces (for example `speed`);
   - on each of the 40 `Input` lines, replace the **last** item (the age) with a value you invent for that person;
   - if you like, change the text after `Title`.

   Leave everything else alone: the first line, the `MeasurementName` line, the `Class` lines, and on every `Input` line the subject name and the class. Do not reorder, add or remove `Input` lines.

4. **Decide on your contrast.** Your copy of the contrast file contains `0 0 0.5 0.5`, which asks "does thickness change with my variable, averaged over the two classes?" You can keep it. To ask a different question, edit the file so that it holds the four numbers for that question (see "The contrast file" above), keeping them on one line separated by spaces.

5. **Check your FSGD file:**

   ```bash
   grep -c '^Input' gender_speed.fsgd
   head -n 8 gender_speed.fsgd
   ```

   The first command must print `40`.

6. **Run the model** with your file names and a new output folder:

   ```bash
   mri_glmfit \
   --y lh.gender_age.thickness.10.mgh \
   --fsgd gender_speed.fsgd dods \
   --C lh-Avg-thickness-speed-Cor.mtx \
   --surf fsaverage lh \
   --cortex \
   --glmdir lh.gender_speed.glmdir
   ```

   The `--y` file stays the same: it is the thickness data, which has not changed.

7. **View the result** at three thresholds. Run this, look, close Freeview, then run it again with `2,5` and with `4,5` in place of `1.3,5`:

   ```bash
   freeview -f $SUBJECTS_DIR/fsaverage/surf/lh.inflated:annot=aparc.annot:annot_outline=1:overlay=lh.gender_speed.glmdir/lh-Avg-thickness-speed-Cor/sig.mgh:overlay_threshold=1.3,5 -viewport 3d -layout 1
   ```

8. **Save two screenshots** (see "Using Freeview for this module" above) and note the threshold shown in each.

**If `mri_glmfit` stops with an error:**

- *It mentions the number of inputs, frames or rows not matching:* your FSGD file no longer has exactly 40 `Input` lines in the original order. Compare it with `gender_age.fsgd`.
- *It cannot read or parse the FSGD file:* look for a missing value at the end of an `Input` line, a variable name with a space in it, or Windows line endings (see the `dos2unix` note above).
- *It complains about the contrast matrix dimensions:* the contrast file must contain exactly four numbers for this design.
- *The output folder already exists from a failed try:* that is fine; running the command again overwrites it.

## Optional videos

You do not need these. They were recorded in earlier years, so paths and some steps differ; where a video and this page disagree, follow this page.

- Exporting FreeSurfer statistics: [https://youtu.be/nqWz6PY7XrQ](https://youtu.be/nqWz6PY7XrQ)
- The group analysis (the first 26 minutes cover the tutorial model; the rest covers making a new model): [https://youtu.be/pEwirpN_3-Q?si=KNm83ogdXEiZWk4G](https://youtu.be/pEwirpN_3-Q?si=KNm83ogdXEiZWk4G)
- A recorded class meeting with an overview of exporting statistics and of the GLM. The link may ask you to sign in and may expire: [https://ufl.zoom.us/rec/share/Sj4uL2Vl9dtC5S7alkZj6sfRJGdRnSVZsO7KfUBWm_5H64hmxaoU1NIhgUTsvfG3.LUeIv6Wuzs9hQ3BW](https://ufl.zoom.us/rec/share/Sj4uL2Vl9dtC5S7alkZj6sfRJGdRnSVZsO7KfUBWm_5H64hmxaoU1NIhgUTsvfG3.LUeIv6Wuzs9hQ3BW)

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
