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

You will initially have separate exports for aseg, left aparc, and right aparc. Combine them using the subject ID to match records. Do not assume that the subjects appear in the same row order in every file. You can use a spreadsheet or another tool to combine the tables.

### Organize the file for a database

Submit one rectangular table in an Excel workbook (`.xlsx`) or a comma-separated file (`.csv`). Use **one row per subject and one column per measurement**, with a single header row. Your table should have two subject rows. This layout should allow someone to import the file and join it to another table using the subject ID without rearranging the data.

- Put `subject_id` in the first column. Use the exact FreeSurfer subject folder names, keep them as text, and include each subject once.
- Give every measurement a unique, descriptive column name. Include the source or atlas, region, hemisphere where applicable, measurement, and units. Use a consistent convention with letters, numbers, and underscores. For example, `aseg_left_hippocampus_volume_mm3` and `aparc_lh_bankssts_thickness_mm` identify different measurements. Keep the corresponding right-hemisphere measurement in its own column.
- Keep measurement cells numeric. Put units in column names, not in the cells. Preserve the exported precision rather than rounding values for presentation.
- Use one data worksheet if submitting Excel. Avoid merged cells, title rows above the headers, blank separator rows, totals rows, and information conveyed only by color. Keep both subjects and all three sets of measurements in the same table.
- Investigate missing values before submitting. Do not replace them with zero or silently drop a subject. If a value remains unavailable, leave the cell blank and explain it in your submission comment. A zero actually reported by FreeSurfer is different from a missing value.

Here is a small example of the layout. **The subject IDs and values are made up**, and only three measurement columns are shown. Your submission should contain your own subject IDs and the full set of required measurements.

| subject_id | aseg_left_hippocampus_volume_mm3 | aparc_lh_bankssts_thickness_mm | aparc_rh_bankssts_thickness_mm |
| --- | --- | --- | --- |
| sub-example01 | 3824.6 | 2.431 | 2.508 |
| sub-example02 | 4107.2 | 2.617 | 2.562 |

A `.csv` file must actually use commas between fields; changing a tab-delimited file's extension does not convert it. Reopen the final file to check that columns are separated correctly and subject IDs have been preserved.

### Check your table

Before submitting, confirm that both subjects have aseg volumes and left and right aparc thickness values, and that there are no duplicate IDs or column names. For each subject, compare a few values from each export with the original `.stats` files. Check the region, hemisphere, measurement, and units as well as the number. A table can look tidy even when values have been matched to the wrong subject.

# Group Analysis

A previous recorded class Zoom recording (watch at 1.5 speed) will provide an overview of FreeSurfer stats exporting and what a GLM is: [https://ufl.zoom.us/rec/share/Sj4uL2Vl9dtC5S7alkZj6sfRJGdRnSVZsO7KfUBWm_5H64hmxaoU1NIhgUTsvfG3.LUeIv6Wuzs9hQ3BW](https://ufl.zoom.us/rec/share/Sj4uL2Vl9dtC5S7alkZj6sfRJGdRnSVZsO7KfUBWm_5H64hmxaoU1NIhgUTsvfG3.LUeIv6Wuzs9hQ3BW)

Follow along with the tutorial to learn how to perform a group analysis (first 26 minutes or so): [https://youtu.be/pEwirpN_3-Q?si=KNm83ogdXEiZWk4G](https://youtu.be/pEwirpN_3-Q?si=KNm83ogdXEiZWk4G)

Link to the tutorial that I follow in the above video: https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/GroupAnalysis 

Below are the steps I use in the video (with some modifications to match the 2026 class data structure).

### Steps to run through the FreeSurfer GLM tutorial in a HiPerGator Desktop session.

**Some of the paths and will be different from year to year. Make sure the paths match where the data are this year and where your directory is.**

I recommend running this in a HiPerGator Desktop session. Request 8 GB of memory and at least 3 hours of time.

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

`module load freesurfer/7.4.1` #Make FreeSurfer 7.4.1 available to use

`export SUBJECTS_DIR=$PWD` #set FreeSurfer's subjects directory to your current location. Alternatively, you can put in the whole path after the equal sign

`echo $SUBJECTS_DIR` #This will verify that SUBJECTS_DIR really is your current location. Make sure the path printed to the screen is where you think you are.

`cd glm && ls` #go in the GLM directory and display contents. The && runs the ls command if the previous command successfully completed.

### Preprocessing for the analysis has already been done.

The file `lh.gender_age.thickness.10.mgh` already contains the 40 subjects' left-hemisphere thickness data mapped to `fsaverage` and smoothed at 10 mm FWHM. **Skip the `mris_preproc` and `mri_surf2surf` steps shown in the video or the full FreeSurfer tutorial.** Start with `mri_glmfit` below; it will create your analysis results.

### This next command runs the general linear model, which is a linear regression. What you are testing is if there is a relationship between cortical thickness and age, adjusting for sex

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
freeview -f $SUBJECTS_DIR/fsaverage/surf/lh.inflated:annot=aparc.annot:annot_outline=1:overlay=lh.gender_age.glmdir/lh-Avg-thickness-age-Cor/sig.mgh:overlay_threshold=1,5 -viewport 3d -layout 1
```
# Stats and Group Cortex GLM Assignment
1. Export aseg regional volumes and left and right aparc mean cortical thickness for both Module3 subjects. Combine the exports into one Excel or CSV table following the [export and formatting guidance above](#exporting-freesurfer-statsmetrics).

If your Module3 processing did not complete or the required statistics files are missing, contact me so I can help or provide data.

2. For the group analysis, your assignment will be to use the tutorial data to run an analysis on the left hemisphere. Create an FSGD file and contrasts for a thickness study. An example is in the tutorial dataset (called gender_age.fsgd) but you will create a new analysis by changing Age to some other continuous variable and modifying the values. An example is if you wanted to assess if there was a relationship between running speed and cortical thickness. You can be creative. You can create a copy of the .fsgd file and modify and rename it. You will also create a copy and rename the contrasts file (lh-Avg-thickness-age-Cor.mtx). You are welcome to modify this as appropriate.

Reuse the tutorial data you set up above. Copy only the small FSGD and contrast text files when creating your new analysis, and choose a distinct `--glmdir` for the new model. Both models can read the same thickness images and surfaces. Keep the same 40 subjects in the same order in your new FSGD file so its rows still match the frames in the prepared thickness file.

For this part of the assignment, you can refer to this tutorial video (start at about 26 minutes):
[https://youtu.be/pEwirpN_3-Q?si=KNm83ogdXEiZWk4G](https://youtu.be/pEwirpN_3-Q?si=KNm83ogdXEiZWk4G)

## What you submit

1. One Excel (`.xlsx`) or CSV (`.csv`) file containing a single table with one row per Module3 subject and clearly labeled columns for aseg volumes and left and right aparc mean cortical thickness. Follow the formatting and checks above.
2. The new fsgd file (sample one in buckner_data/tutorial_subjs/group_analysis_tutorial/glm/)
3. The new contrasts file (sample one in the same location as above)
4. Two screenshots of the results displayed in Freeview.
