> **Storage:** Export statistics directly from your existing Module3 FreeSurfer directory, with output tables in your own working folder. Keep one copy of the group tutorial inputs for all your models. See [Managing course storage](Managing-course-storage).

# Exporting FreeSurfer stats/metrics

Walk-through video here (most of this is repeated in the Zoom link below, if you prefer). I recommend watching this and then skipping the first part of the Zoom meeting.

[https://youtu.be/nqWz6PY7XrQ](https://youtu.be/nqWz6PY7XrQ)


Commands of interest

[https://surfer.nmr.mgh.harvard.edu/fswiki/asegstats2table](https://surfer.nmr.mgh.harvard.edu/fswiki/asegstats2table)

[https://surfer.nmr.mgh.harvard.edu/fswiki/aparcstats2table](https://surfer.nmr.mgh.harvard.edu/fswiki/aparcstats2table)

Reminder: You will need to set your FreeSurfer subjects directory: `export SUBJECTS_DIR=/path/to/directory`

# Group Analysis

A previous recorded class Zoom recording (watch at 1.5 speed) will provide an overview of FreeSurfer stats exporting and what a GLM is: [https://ufl.zoom.us/rec/share/Sj4uL2Vl9dtC5S7alkZj6sfRJGdRnSVZsO7KfUBWm_5H64hmxaoU1NIhgUTsvfG3.LUeIv6Wuzs9hQ3BW](https://ufl.zoom.us/rec/share/Sj4uL2Vl9dtC5S7alkZj6sfRJGdRnSVZsO7KfUBWm_5H64hmxaoU1NIhgUTsvfG3.LUeIv6Wuzs9hQ3BW)

Follow along with the tutorial to learn how to perform a group analysis (first 26 minutes or so): [https://youtu.be/pEwirpN_3-Q?si=KNm83ogdXEiZWk4G](https://youtu.be/pEwirpN_3-Q?si=KNm83ogdXEiZWk4G)


Link to the tutorial that I follow in the above video: https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/GroupAnalysis 

Here are the commands I use in the video (with some modifications to match the 2026 class data structure)

### Steps to run through the FreeSurfer GLM tutorial in a HiPerGator Desktop session.

**Some of the paths may be different from year to year. Make sure the paths match where the data are this year and where your directory is.**

I recommend running this in a HiPerGator Desktop session. Request 8 GB of memory and at least 3 hours of time.

Use the smaller **`tutorial_data_glm.tar.gz`** archive for this assignment (about **31 MB**, compared with 8.87 GB for the full tutorial archive). It contains the prepared left-hemisphere thickness data for 40 subjects, the example FSGD and contrast files, and the `fsaverage` files needed for the GLM and Freeview. The unrelated tutorials, individual subject data, preprocessing intermediates, and example analysis results have been removed.

We will extract from the **shared** archive directly into one personal Module5 folder. Do not copy the archive first. No exclusion options or cleanup commands are needed.

The instructor should place `tutorial_data_glm.tar.gz` in `/blue/psb4353c/share/data/Module5/` before students run the setup below.

If you already extracted the tutorial earlier, reuse that directory and skip the setup block. In particular, do not extract a second copy for the assignment at the bottom of this page.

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

The archive preserves the original folder layout, including the `fsaverage` link to `../fsaverage`. Keep the extracted folders together so that link continues to work.

Enter the extracted group-analysis folder (update this path if you already used another location):

```bash
cd "/blue/psb4353c/share/students/$USER/Module5/tutorial_data_20190918_1558/buckner_data/tutorial_subjs/group_analysis_tutorial"
```

`module load freesurfer/7.4.1` #Make FreeSurfer 7.4.1 available to use

`export SUBJECTS_DIR=$PWD` #set FreeSurfer's subjects directory to your current location. Alternatively, you can put in the whole path after the equal sign

`echo $SUBJECTS_DIR` #This will verify that SUBJECTS_DIR really is your current location. Make sure the path printed to the screen is where you think you are.

`cd glm && ls` #go in the GLM directory and display contents. The && runs the ls command if the previous command successfully completed.

### Preprocessing for the analysis has already been done.

The file `lh.gender_age.thickness.10.mgh` already contains the 40 subjects' left-hemisphere thickness data mapped to `fsaverage` and smoothed at 10 mm FWHM. **Skip the `mris_preproc` and `mri_surf2surf` steps shown in the video or the full FreeSurfer tutorial.** The compact archive does not include the individual subject data or unsmoothed intermediate needed to rerun those steps. Start with `mri_glmfit` below; it will create your analysis results.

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
1. Using the data you previously processed for Module3 (e.g., /blue/psb4353c/share/students/[your gatorlink]/ADNI_bids/derivatives/freesurfer), export aseg and aparc stats for subjects. For the homework you will submit one Excel or csv file with the aseg, and left and right aparc stats for the subjects.

The compact GLM archive does not contain the Module3 reconstructions or their aseg/aparc statistics. Use your existing Module3 data for this part.

Hint: you will need to set your SUBJECTS_DIR first. Also, if your processing for that assignment did not complete, this step will fail. If you have issues, contact me and I can provide data.

Example here for how to export the aseg stats: [https://surfer.nmr.mgh.harvard.edu/fswiki/asegstats2table](https://surfer.nmr.mgh.harvard.edu/fswiki/asegstats2table)

And here for the aparc (cortical) stats: [https://surfer.nmr.mgh.harvard.edu/fswiki/aparcstats2table](https://surfer.nmr.mgh.harvard.edu/fswiki/aparcstats2table)

2. For the group analysis, your assignment will be to use the tutorial data to run an analysis on the left hemisphere. Create an FSGD file and contrasts for a thickness study. An example is in the tutorial dataset (called gender_age.fsgd) but you will create a new analysis by changing Age to some other continuous variable and modifying the values. An example is if you wanted to assess if there was a relationship between running speed and cortical thickness. You can be creative. You can create a copy of the .fsgd file and modify and rename it. You will also create a copy and rename the contrasts file (lh-Avg-thickness-age-Cor.mtx). You are welcome to modify this as appropriate.

Reuse the tutorial data you set up above. Copy only the small FSGD and contrast text files when creating your new analysis, and choose a distinct `--glmdir` for the new model. Both models can read the same thickness images and surfaces. Keep the same 40 subjects in the same order in your new FSGD file so its rows still match the frames in the prepared thickness file.

For this part of the assignment, you can refer to this tutorial video (start at about 26 minutes):
[https://youtu.be/pEwirpN_3-Q?si=KNm83ogdXEiZWk4G](https://youtu.be/pEwirpN_3-Q?si=KNm83ogdXEiZWk4G)

## What you submit

1. An Excel or CSV file with the aseg and aparc values from both brains.
2. The new fsgd file (sample one in buckner_data/tutorial_subjs/group_analysis_tutorial/glm/)
3. The new contrasts file (sample one in the same location as above)
4. Two screenshots of the results displayed in Freeview.
