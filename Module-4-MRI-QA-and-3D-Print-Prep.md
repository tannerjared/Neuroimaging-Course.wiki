> **Storage:** Reuse the FreeSurfer subjects you already created in Module3. Do not copy the whole Module3 or Module4 folder. Run the shared `.sif` containers from their existing paths. CAT12 needs only the two T1 images copied into your own CAT12 working folder, once. See [Managing course storage](Managing-course-storage).

# View FreeSurfer Output

If you do not know how to view the FreeSurfer output on HiPerGator, watch this video for an extended walk-through (I recommend watching at 1.5 speed). This was recorded in a previous semester so update paths accordingly! Also, logging in to HiPerGator and interacting with files and applications has changed somewhat, but this should be close enough to figure out. 

https://youtu.be/kEZKqIcwIKE

The written steps, for this year's paths:

1. In Open OnDemand (`ood.rc.ufl.edu`), open **Interactive Apps** and choose **HiPerGator Desktop**. Request 2 cores, 8 GB of memory and 2 hours with the class account. See [Getting a compute session on HiPerGator](Getting-a-compute-session-on-HiPerGator).
2. When the desktop opens, start a terminal from the Applications menu.
3. Load FreeSurfer, go to your FreeSurfer results, and open one subject in Freeview:

```bash
module load freesurfer/7.4.1
cd /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer

freeview -v sub-6303/mri/T1.mgz sub-6303/mri/brainmask.mgz \
  -f sub-6303/surf/lh.white:edgecolor=blue sub-6303/surf/lh.pial:edgecolor=red \
     sub-6303/surf/rh.white:edgecolor=blue sub-6303/surf/rh.pial:edgecolor=red
```

The blue line is the boundary between white and gray matter; the red line is the outer surface of the cortex. Cortical thickness is the distance between them. Scroll through the slices (Page Up and Page Down, or the arrow keys) and check that the red line follows the edge of the brain and does not include skull or membrane.

# FreeSurfer Quality Assessment

There are many ways to assess the quality of FreeSurfer outputs. These would only be a small part of that assessment. We will not cover editing and reprocessing files, although that might need to be done in some instances. There are fairly standardized methods for doing that but we won't cover them.

What we will do for quality assessment is use two semi-automated tools to provide a way to view the images and outputs. These will also provide some metrics of quality that can be considered in analyses.

Doing the first tutorial requires you to have completed the two recon-all commands. Some students had issues with running out of memory. Rather than keeping trying over and over, I've made the two processed brains available to students who need these. Copy only a missing subject that you need, once, into your existing `Module3/ADNI_bids/derivatives/freesurfer` directory. Do not merge it into a partial subject directory; ask me to help resolve that first. These must be private copies because the steps below may rename surface files.

The processed brains are in `/blue/psb4353c/share/data/Module4`

Again, only copy those if your processing for Module 3 failed and I already gave you credit for it.

1. This tutorial will cover the two quality checking methods: [https://youtu.be/Ws_hHB8We4A?si=f8ZXF8q3-asGkfpv](https://youtu.be/Ws_hHB8We4A?si=f8ZXF8q3-asGkfpv)

Key commands are as follows (this assumes you are in your freesurfer output directory where the recon-all command saved the processed images). This will need to be changed to match what you called your subjects (some of you have done 011_S_6303 or sub-6303 or something like that -- pay attention to names and paths). Again, **remember that where files are in the video might not match where yours are. Update paths to match where your data are**.

Do not run this on the login node. Use the terminal in your HiPerGator Desktop session, or start an `srun` session with 8 GB of memory (see [Getting a compute session on HiPerGator](Getting-a-compute-session-on-HiPerGator)).

If you want to copy and paste commands or text to and from HiPerGator Desktop, watch this video for a guide: [https://youtu.be/ySCf4VEERMk](https://youtu.be/ySCf4VEERMk). I also go through that briefly in the video linked previously.

```
#This mkdir command assumes you are where you want to make this directory. I was in my freesurfer output directory so you'll want to run something like this first (update as appropriate to match where your freesurfer output directory is):

cd /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer

mkdir fsqc_out

apptainer run -B $PWD:/in -B $PWD/fsqc_out:/out /blue/psb4353c/share/data/neurotools/fsqc.sif --subjects_dir /in --subjects sub-6303 sub-6367 --output_dir /out --skullstrip-html --surfaces-html --screenshots-html --fornix-html

#In the previous command $PWD is a variable that holds the path of your current directory. Only use this if you are in the directory where the data are. Otherwise put in the full path (usually safer). Something like: apptainer run -B /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer:/in

#Pay attention to spaces in the apptainer command. There are places where there are no spaces. Also, pay attention to the dashes. Some of them are single and some are double.
```
**Important**: If you receive an error like this when trying to run the fsqc.sif container, you either have an incomplete FreeSurfer processing or your lh.pial and rh.pial files are named something different.

```
[WARNING: warnings.py:  109]: /app/fsqc/fsqc/fsqcMain.py:1203: UserWarning: Could not find /in/sub-6303/surf/lh.pial for subject sub-6303
  warnings.warn(
```
In that case, first check that `recon-all` finished (your Module 3 log ends with "finished without error"). If it did, make a real copy of each surface under the name FSQC expects. This keeps the original `.T1` files in place (update paths as needed):
```
cd /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer/sub-6303/surf/
cp --remove-destination lh.pial.T1 lh.pial
cp --remove-destination rh.pial.T1 rh.pial
cd /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer/sub-6367/surf/
cp --remove-destination lh.pial.T1 lh.pial
cp --remove-destination rh.pial.T1 rh.pial
```
Then run the `apptainer` command again.

### Reading the FSQC report

Open `fsqc_out/fsqc-results.html` (in the Open OnDemand **Files** view, or download it). For each subject, look at:

- **Skull strip:** the outline should follow the brain, with no skull or eye included and no brain cut off.
- **Surfaces:** the white and pial lines should follow the anatomy on every slice shown.
- **Holes and defects** (in `fsqc-results.csv`): counts of topological errors in the first-pass surface. More defects usually mean more motion or noise in the scan.
- **Signal-to-noise columns:** higher is better; compare your two subjects with each other.

# Assessing Structural MRI Image Quality with CAT12

**If you follow along with the video [https://youtu.be/Ws_hHB8We4A?si=f8ZXF8q3-asGkfpv](https://youtu.be/Ws_hHB8We4A?si=f8ZXF8q3-asGkfpv), update paths accordingly. Also, do Step 1 below first.**

This tutorial covers how to assess T1-weighted image quality using the CAT12 toolbox. This process runs on MATLAB using SPM12 (Statistical Parametric Mapping) and should be performed on NIfTI files that have been converted from DICOMs. You can run this pipeline either in parallel with FreeSurfer or prior to it, using the output to decide if the data quality is sufficient for further processing.

## Step 1: File Preparation in HiPerGator
Set up a working folder and copy your two T1 NIfTI files into it. CAT12 writes its results beside its input files, which is why this one small copy is needed. Paste these lines into a HiPerGator terminal:

```bash
cd /blue/psb4353c/share/students/$USER/Module3/ADNI_bids
mkdir -p derivatives/CAT12
cp -n sub-*/ses-01/anat/*_T1w.nii.gz derivatives/CAT12/
ls -lh derivatives/CAT12
```

You should see two files, one per subject. `cp -n` will not overwrite a file that is already there, so running this twice is harmless. You do not need the JSON files for this step. The `CAT12` folder is both your input and your output directory.

## Step 2: Launching MATLAB
CAT12 needs more resources than a terminal session, so we use the MATLAB app with the class burst QOS.

1. Return to the HiPerGator OnDemand dashboard (`ood.rc.ufl.edu`).
2. Go to **Interactive Apps** and select **MATLAB**.
3. Configure your session with the following settings:
   * **MATLAB Version:** R2024b (the same version as Module 7)
   * **CPU Cores:** 6
   * **RAM:** 24 GB
   * **Account:** `psb4353c`
   * **QoS:** type `psb4353c-b` (the burst QOS, which keeps the dedicated class cores free for others)
   * **Time:** 4 hours
   * **Partition:** Default
4. Click **Launch** and wait for the resources to become available (this may take a few minutes with the burst QOS). Once ready, click to launch the MATLAB interface. MATLAB can take a few minutes to start. Be patient: once "Initializing" no longer shows in the lower left of the MATLAB window, you are ready to proceed.

<!-- INSTRUCTOR: this page previously said R2025b and 8 hours, while Module 7 said 2025b was unstable. Both pages now say R2024b. Please confirm by running this module once on that version. -->

## Step 3: Tell MATLAB where SPM12 and CAT12 are
MATLAB needs to know where the SPM12 software is located. CAT12 is inside it.

In the MATLAB Command Window, type this line and press Enter:

```matlab
addpath('/blue/psb4353c/share/data/neurotools/spm12')
```

This lasts until you close MATLAB. In a new MATLAB session, type it again.

If you prefer menus: click **Set Path** in the top menu, click **Add Folder**, browse to `/blue/psb4353c/share/data/neurotools/`, select the `spm12` folder, then click **Close**. If MATLAB asks whether to save the path for future sessions, choose **No**. If the file browser cannot see `/blue/psb4353c`, use the `addpath` line instead.

## Step 3 Alternative: Errors with SPM
If you type `spm` and there is an error opening the software, check that you typed the `addpath` line exactly, including the quotation marks. If it still fails, tell the instructor before doing anything else.

### Use a private software installation only if the instructor directs you to

A path or permissions error usually should be fixed in the shared installation, rather than creating a full software copy for every student. If a private installation is needed, create it once and reuse it for Modules 4, 7, and 9. Do not copy software into each module.

1. Log into the HiPerGator OnDemand service via your web browser.
2. Open a Terminal session.
3. If instructed to install a private copy, paste this block into the Terminal. It extracts directly from the shared archives and stops if your `neurotools` folder already exists. If it stops, inspect that folder with the instructor instead of installing another copy.

    ```bash
    bash <<'BASH'
    set -euo pipefail
    base=/blue/psb4353c/share/students/$USER/neurotools
    source_dir=/blue/psb4353c/share/data/neurotools
    test -r "$source_dir/spm12.zip"
    test -r "$source_dir/cat12_latest.zip"
    if [ -e "$base" ] || [ -L "$base" ]; then
        echo "STOP: $base already exists. Reuse or inspect the existing installation."
        exit 1
    fi
    mkdir -p "$(dirname "$base")"
    mkdir "$base"
    unzip -q "$source_dir/spm12.zip" -d "$base/spm12"
    unzip -q "$source_dir/cat12_latest.zip" -d "$base/cat12"
    test -d "$base/spm12/toolbox"
    if [ -e "$base/spm12/toolbox/cat12" ]; then
        echo "STOP: CAT12 is already present. Ask the instructor to check the archive layout."
        exit 1
    fi
    mv "$base/cat12" "$base/spm12/toolbox/cat12"
    BASH
    ```
4. In MATLAB, use your private copy in place of the shared one. Type this line with your own Gatorlink ID (MATLAB does not understand `$USER`):

    ```matlab
    addpath('/blue/psb4353c/share/students/YOUR_GATORLINK/neurotools/spm12')
    ```
5. Proceed with Steps 4 and 5.

## Step 4: Running the CAT12 Pipeline
1. In the MATLAB Command Window, type `spm` (all lowercase) and press Enter.
2. When the SPM menu appears, click on **PET & VBM**. SPM12 will initialize in the background.
3. In the new SPM12 window, click the **Toolbox** dropdown menu and select **cat12**.
4. Click on **Segment**. The Batch Editor window will open.
5. In the Batch Editor, find the setting **Split job into separate processes**. It should show the number of cores you requested (6).
6. Under the **Volumes** section, double-click to specify your files.
7. Navigate to your CAT12 folder. Type your actual Gatorlink ID in the path: `/blue/psb4353c/share/students/YOUR_GATORLINK/Module3/ADNI_bids/derivatives/CAT12`. Make sure you are where you have the data!
8. Select the two T1 NIfTI files you copied earlier (Shift-click to select multiple) and click **Done**.
9. *(Optional but recommended)* Scroll down to the Atlas settings and change **Atlas: Hammers - Free Academic Use** to **Yes**.
10. Leave all other settings as default.
11. Click the green **Play** button (Run Batch) at the top of the window to start processing.

## Step 5: Monitoring and Reviewing Results
1. Processing begins. CAT12 starts one background process per brain, so your two brains run at the same time, and the main MATLAB window may look idle while they work.
2. This process takes approximately 50 to 60 minutes per brain. You can safely close your browser tab, leave the job running, and return later to check the progress via the MATLAB output logs.
3. **Once the job finishes successfully**, close MATLAB. **Closing MATLAB will automatically end the HiPerGator session and free up resources.**
4. To view your visual reports, log on to ood.rc.ufl.edu.
5. Navigate back to your `derivatives/CAT12` folder using the **Files** menu (not in a terminal or HiPerGator Desktop session). You will see four new folders generated by the pipeline: `mri`, `report`, `label`, and `surf`.
6. Open the `report` folder. You can download and open the generated PDF or JPEG file directly to your computer to view them.

### Interpreting the CAT12 Report
The report gives several measures that you can use to judge a scan and, in research, to include as covariates:
* **Image Quality Rating (IQR):** a single score that combines the scan's noise, bias (uneven brightness) and resolution. The report prints it as a percentage with a letter grade from A (best) to F; the CAT12 manual gives the meaning of each grade. Look at the three component ratings to see what is pulling a score down.
* **Surface Euler number / defect measures:** a count of topological errors (holes and handles) in the first version of the cortical surface. More defects usually mean more motion or noise. FSQC reports the FreeSurfer equivalent as holes and defects, so you can compare the two tools on the same brain.
* **Tissue Volumes:** the volumes of gray matter, white matter and cerebrospinal fluid (CSF), each also given as a percentage of **total intracranial volume (TIV)**, the space inside the skull. A high CSF percentage (for example 34% compared with 23%) together with enlarged ventricles can indicate atrophy, older age, or conditions like dementia. You will use TIV again as a covariate in Module 7.
* **Cortical Thickness:** the average thickness of the cortex (e.g., 2.34 mm vs 2.16 mm) alongside thickness maps.

### Check your understanding
1. Which of your two brains has the lower quality rating, and which component (noise, bias or resolution) drives it?
2. One brain has a noticeably higher CSF percentage than the other. Give two explanations, one biological and one technical.
3. Would you include both brains in a cortical thickness study? Support your answer with one number and one image from your reports.

**For the homework, submit the PDF or JPEG of the image quality report**

# Preparing for 3D Printing

This is more for fun, but it gives you more experience with scripting and with FreeSurfer output. You only need to prepare one brain for the homework.

The job has two steps, and one script runs both:

1. **Make surface files.** FSQC, the tool you used above, has a `--shape` option. With it, FSQC also writes your subject's cortical surfaces and surfaces for the deep structures as `.vtk` files, in a folder called `brainprint`.
2. **Build the printable model.** The class print-preparation container (`3dprintprep_latest.sif`) converts those surfaces to STL, the file format 3D printers and slicers read. It joins the two hemispheres and smooths the cortex. It then joins the cerebellum, brainstem, corpus callosum and deep structures (thalamus, caudate, putamen, accumbens, pallidum, hippocampus, amygdala and ventral diencephalon), smooths them, and merges everything into one file. The ventricles and CSF are left out on purpose: including them wraps an unwanted shell around the brain.

**Before you start**

- Use a FreeSurfer subject you already finished in Module 3. Do not copy the subject into Module 4 or run FreeSurfer again for this.
- The subject's `surf` folder must contain files named `lh.pial` and `rh.pial`. If FSQC warned earlier on this page that it could not find them, make the copies described there (the `cp --remove-destination` lines) before you submit this job. The script checks for these files and stops if they are missing.

## Step 1: Save the job script

Save the block below as `3dprep.sh` in your own Module 3 folder (or anywhere in your student directory). **Change your email address and the three lines in the marked box.** Pay attention to the names you used in Module 3: `sub-6303` is only an example. Keep the account and QoS unless I tell you to change them.

```bash
#!/bin/bash
#SBATCH --job-name=3dprintprep
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=YOUR_GATORLINK@ufl.edu
#SBATCH --ntasks=1
#SBATCH --mem=8gb
#SBATCH --time=00:40:00
#SBATCH --account=psb4353c
#SBATCH --qos=psb4353c
#SBATCH --output=3dprintprep_%j.log

pwd; hostname; date

# ====================== EDIT THESE THREE LINES (and the email address above) ======================
# 1. Your GatorLink ID
USERNAME="your_username"
# 2. The subject to prepare. One brain is enough. For two, separate the names with a space.
SUBJECTS="sub-6303"
# 3. The folder that holds your FreeSurfer subjects
BASE_DIR="/blue/psb4353c/share/students/${USERNAME}/Module3/ADNI_bids/derivatives/freesurfer"
# ==================================================================================================

TOOLS="/blue/psb4353c/share/data/neurotools"
OUT_DIR="${BASE_DIR}/3dprint"

if [ "$USERNAME" = "your_username" ]; then
    echo "STOP: Edit USERNAME, SUBJECTS and BASE_DIR, and the email address, before submitting."
    exit 1
fi
cd "$BASE_DIR" || { echo "STOP: Could not find $BASE_DIR"; exit 1; }
for SUBJ in $SUBJECTS; do
    if [ ! -e "$SUBJ/mri/aseg.mgz" ]; then
        echo "STOP: $BASE_DIR/$SUBJ/mri/aseg.mgz is missing. Check the subject name and that recon-all finished."
        exit 1
    fi
    for FILE in surf/lh.pial surf/rh.pial; do
        if [ ! -e "$SUBJ/$FILE" ]; then
            echo "STOP: $BASE_DIR/$SUBJ/$FILE is missing. See 'Before you start' in the 3D printing section of the Module 4 page."
            exit 1
        fi
    done
    if [ -e "$OUT_DIR/$SUBJ.stl" ]; then
        echo "STOP: $OUT_DIR/$SUBJ.stl already exists. Look at it before running this again."
        exit 1
    fi
done
mkdir -p "$OUT_DIR"

# FSQC's shape option uses FreeSurfer programs, so FreeSurfer is loaded here
# and made visible inside the FSQC container.
module load freesurfer/7.4.1

echo "Step 1: making surface files with FSQC (shape option)..."
# -B /apps lets the container see the FreeSurfer license file
apptainer run \
    --env FREESURFER_HOME=/opt/freesurfer \
    --env FS_LICENSE=/apps/freesurfer/license/license.txt \
    --env PATH=/opt/freesurfer/bin:$PATH \
    -B "$PWD":/in \
    -B "$OUT_DIR":/out \
    -B /apps \
    -B "$FREESURFER_HOME":/opt/freesurfer \
    "$TOOLS/fsqc.sif" \
    --subjects_dir /in \
    --subjects $SUBJECTS \
    --output_dir /out \
    --shape

echo "Step 2: building the STL model..."
for SUBJ in $SUBJECTS; do
    SURFACES="$OUT_DIR/brainprint/$SUBJ/surfaces"
    if [ ! -d "$SURFACES" ]; then
        echo "STOP: $SURFACES was not created. Step 1 failed; read the messages above."
        exit 1
    fi
    echo "Preparing $SUBJ..."
    apptainer run \
        -B "$SURFACES":/in \
        -B "$OUT_DIR":/out \
        "$TOOLS/3dprintprep_latest.sif" \
        /in \
        "/out/$SUBJ.stl"
    if [ ! -s "$OUT_DIR/$SUBJ.stl" ]; then
        echo "STOP: $OUT_DIR/$SUBJ.stl was not created. Step 2 failed; read the messages above."
        exit 1
    fi
done

echo "Finished. Your STL files are in $OUT_DIR"
date
```

<!-- INSTRUCTOR: this is your Spring 2026 student script (Module4/3dprep.sh on the class drive) with this year's account and paths, the container name changed to 3dprintprep_latest.sif, one subject by default, and checks added before the work starts. The container contents were inspected (it runs /app/3Dprintprep.py on a BrainPrint surfaces folder and an output file name), and FSQC 2.1.7 in fsqc.sif writes the file names that script expects. The whole job has not been run with this year's containers: run it once on one class subject on HiPerGator before students do. The course repository's tools/freesurfer-to-stl folder holds a different, "direct" exporter that this page no longer uses. -->

## Step 2: Submit the job

Do not run this on the login node. From the folder where you saved the script:

```bash
sbatch 3dprep.sh
squeue -u $USER
```

The job has a 40-minute time limit. When it no longer appears in `squeue`, read `3dprintprep_JOBID.log` (the number is the one `sbatch` printed). The last lines should say `Finished` and name your STL file. If the log says `STOP`, read that line: it tells you what to fix. Do not resubmit until you have read the log.

## Step 3: Find and inspect your model

With the example settings, your model is:

```text
/blue/psb4353c/share/students/YOUR_GATORLINK/Module3/ADNI_bids/derivatives/freesurfer/3dprint/sub-6303.stl
```

The `3dprint` folder also holds:

- `brainprint/sub-6303/surfaces`: the surface files from step 1 and the pieces made along the way. `cortex.stl` and `non-cortex.stl` are the joined pieces before smoothing; `cortex_smoothed.stl` and `non-cortex_smoothed.stl` are the two halves of your final model.
- FSQC's own results table and log from step 1. You do not need them for this part.

Open the STL in ParaView on HiPerGator, or download it and open it on your own computer (Preview on a Mac and 3D Viewer on Windows both work). Check that it looks like a brain: both hemispheres, the cerebellum and the brainstem, with no shell around the outside.

The `brainprint` folder is large, about half a gigabyte for one brain. Keep it until your work is graded; after that the instructor can help you remove it, because only the final STL is needed.

A note if you want to print it (not needed for this assignment): the model is several anatomical pieces placed together, not one fused solid. Open it in a slicer, let the slicer repair it, choose how it should rest on the print bed, and add supports before printing.

## Using the container on your own computer

The same tool is published as a Docker image, [`jjtanner/3dprintprep`](https://hub.docker.com/r/jjtanner/3dprintprep), and its code is at [github.com/tannerjared/3DprintfromFreeSurfer](https://github.com/tannerjared/3DprintfromFreeSurfer). It still needs the surface files from step 1, so you need FSQC and FreeSurfer, or a `surfaces` folder you made on HiPerGator. From a folder that contains `surfaces` and an empty folder named `out`:

```bash
docker run --rm \
  -v "$PWD/surfaces:/in" \
  -v "$PWD/out:/out" \
  jjtanner/3dprintprep:latest \
  /in /out/sub-6303.stl
```

The [print-preparation video](https://youtu.be/ROm5F_075ac) shows this workflow with paths from an earlier year. Where it differs from this page, use this page.

# What you submit
The goal of this module is to use two semi-automated software packages to run quality assessment on T1 NIfTI files and on FreeSurfer processed images.

1. The fsqc-results.html and fsqc-results.csv files in the fsqc output directory you created.
2. The two .jpg or .pdf reports from the CAT12 processing (this processing is run on the original T1 NIfTI images and not any FreeSurfer-processed ones). These should be in your CAT12 output directory you created within the report subdirectory.
3. You only need to do the 3D printing preparation on one brain. If you ran a script, submit the .log file and/or a screenshot of the open .stl file (in Paraview on HiPerGator or, you can download the file and open in Preview on a Mac or 3D Viewer or similar on Windows).

**Understanding check (part of this assignment).** Also complete the **Module 4 understanding check** in Canvas by the same due date. It has five multiple-choice questions on the main ideas of this page and two short answers about your own results, so do it after you have looked at both brains. Keep this page open while you answer, along with both CAT12 reports, your FSQC results and Freeview. The "Check your understanding" questions on this page are practice for it.
