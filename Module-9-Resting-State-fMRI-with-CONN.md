## Set up one CONN workspace

Use one writable `Module9` folder in your student directory. Copy only the assigned subjects' original anatomical and functional inputs and required covariates, once, following the dataset layout demonstrated in the video. Do not copy preprocessed data, another student's project, or the entire course directory. For this workflow, keep private working inputs: preprocessing can write files alongside the images, so do not replace them with links to shared originals without a tested instructor setup.

Use the shared SPM/CONN installations rather than copying software into Module9. Save your CONN project in your own Module9 directory. When returning to the assignment, open that project; do not start another full project or repeat completed preprocessing. Use the same project's second-level tools for additional analyses.

Keep both the project `.mat` file and its associated data/results folders through grading. A project file alone is not a backup of the images it refers to. Do not move those folders, remove intermediates during processing, or delete files to save space without checking their role with the instructor. See [Managing course storage](Managing-course-storage).

CONN is a front-end for SPM, which is one of the most influential fMRI software packages.

Spend time on the CONN website: [https://web.conn-toolbox.org/](https://web.conn-toolbox.org/)

Watch the CONN tutorials from the development team: [https://web.conn-toolbox.org/tutorials](https://web.conn-toolbox.org/tutorials)

Here's a brief manual for CONN that's worth being aware of if you have any questions but reviewing it isn't necessary for the homework: [https://web.conn-toolbox.org/resources/manual](https://web.conn-toolbox.org/resources/manual)

Here is the full manual for the software for additional information (useful if you use CONN for research): [https://ufl.instructure.com/courses/499417/files/86163498?wrap=1](https://web.conn-toolbox.org/resources/conn-documentation/manual)

Other tutorials are available here if you need them (much better than mine but not specific to the homework). If you get stuck, I strongly recommend going through these: [https://andysbrainbook.readthedocs.io/en/latest/FunctionalConnectivity/CONN_Overview.html](https://andysbrainbook.readthedocs.io/en/latest/FunctionalConnectivity/CONN_Overview.html)

When you are done with this, move on to the next step.

This video will walk you through preprocessing data and running an analysis. This assignment will take multiple hours to finish, although you do not need to be at the computer for much of that!

This video is not pre-scripted but will give an overview of the entire process.

[https://youtu.be/9COgcaLBsok](https://youtu.be/9COgcaLBsok)

There are other analyses you can do. I encourage you to figure out one additional analysis I did not demonstrate.

After going through the video, you should be done with the homework, other than taking a screenshot of some results! Again, I recommend you try doing a different analysis. This might require creating a different 2nd-level covariate.

If you get stuck, I strongly recommend going through these tutorials. They are not specific to our homework data, but they will help you troubleshoot: [https://andysbrainbook.readthedocs.io/en/latest/FunctionalConnectivity/CONN_Overview.html](https://andysbrainbook.readthedocs.io/en/latest/FunctionalConnectivity/CONN_Overview.html)

If you are missing the HPC Slurm profile in CONN follow these instructions to add one (these instructions are slightly dated but should work):
[https://youtu.be/JREsfLO3ukI](https://youtu.be/JREsfLO3ukI)

When you add this, **check the box to make it the default profile**. Also, if you'd like you can check **Check job status automatically**.

There might be a profile called something like "Slurm distributed processing" you can select, edit to match what's below, and then set as the default profile.

Here is what goes in the profile (also in the YouTube video description):

```
#Profile name

HPC Slurm

#Command used to submit a job

sbatch --job-name=JOBLABEL --error=STDERR --output=STDOUT OPTS SCRIPT

#Command used to delete a submitted job (optional)

scancel JOBID

#Command used to check the status of a submitted job (optional)

squeue --jobs=JOBID

#Additional submit settings (optional)

#in-file

#SBATCH --time=20:00:00

#SBATCH --mem=8gb

#SBATCH --account=psb4353c

#SBATCH --qos=psb4353c-b
```


The videos below are from past years and can be referenced for more discussion but do not have to be viewed because much of the information is covered above.

[https://youtu.be/-AYM2jnyUjg](https://youtu.be/-AYM2jnyUjg)

#1: This video covers displaying ROI-to-ROI results.

[https://youtu.be/5RRopVj4TIU](https://youtu.be/5RRopVj4TIU)


#2 (watch the first part of option 1 video to see setting up covariates): Displaying seed/ROI to voxel.

[https://youtu.be/jor2rQx85Sk](https://youtu.be/jor2rQx85Sk)

Running CONN on HiPerGator:
[https://youtu.be/nTsJfkzxxT4](https://youtu.be/nTsJfkzxxT4)

Here is a video walking you through running simple 2nd level analyses and displaying the results (from past years):
[https://youtu.be/iI9UZoyn318](https://youtu.be/iI9UZoyn318)

## What you do
Using a set of provided subjects with fMRI data, process the data through and including the 2nd level analysis stage using CONN. Covariates will be provided for you to input. This homework is due at the end of the weeks covering CONN.

## What you turn in
A screenshot of a second-level analysis. You do not need to have any covariates, although I recommend you have at least one. You can submit a picture of either a seed to voxel (shown in the video) or ROI to ROI connection (shown with a different dataset in a different video listed on the module page).
