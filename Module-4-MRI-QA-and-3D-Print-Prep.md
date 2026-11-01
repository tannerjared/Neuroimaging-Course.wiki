> **Storage:** Reuse the FreeSurfer subjects you already created in Module3. Do not copy the whole Module3 or Module4 folder. Run the shared `.sif` containers from their existing paths. CAT12 needs only the two T1 images copied into your own CAT12 working folder, once. See [Managing course storage](Managing-course-storage).

# View FreeSurfer Output

If you do not know how to view the FreeSurfer output on HiPerGator, watch this video for an extended walk-through (I recommend watching at 1.5 speed). This was recorded in a previous semester so update paths accordingly! Also, logging in to HiPerGator and interacting with files and applications has changed somewhat, but this should be close enough to figure out. 

https://youtu.be/kEZKqIcwIKE

# FreeSurfer Quality Assessment

There are many ways to assess the quality of FreeSurfer outputs. These would only be a small part of that assessment. We will not cover editing and reprocessing files, although that might need to be done in some instances. There are fairly standardized methods for doing that but we won't cover them.

What we will do for quality assessment is use two semi-automated tools to provide a way to view the images and outputs. These will also provide some metrics of quality that can be considered in analyses.

Doing the first tutorial requires you to have completed the two recon-all commands. Some students had issues with running out of memory. Rather than keeping trying over and over, I've made the two processed brains available to students who need these. Copy only a missing subject that you need, once, into your existing `Module3/ADNI_bids/derivatives/freesurfer` directory. Do not merge it into a partial subject directory; ask me to help resolve that first. These must be private copies because the steps below may rename surface files.

The processed brains are in `/blue/psb4353c/share/data/Module4`

Again, only copy those if your processing for Module 3 failed and I already gave you credit for it.

1. This tutorial will cover the two quality checking methods: [https://youtu.be/Ws_hHB8We4A?si=f8ZXF8q3-asGkfpv](https://youtu.be/Ws_hHB8We4A?si=f8ZXF8q3-asGkfpv)

Key commands are as follows (this assumes you are in your freesurfer output directory where the recon-all command saved the processed images). This will need to be changed to match what you called your subjects (some of you have done 011_S_6303 or sub-6303 or something like that -- pay attention to names and paths). Again, **remember that where files are in the video might not match where yours are. Update paths to match where your data are**.

Do not run this on the login terminal.

If you want to copy and paste commands or text to and from HiPerGator Desktop, watch this video for a guide: [https://youtu.be/ySCf4VEERMk](https://youtu.be/ySCf4VEERMk). I also go through that briefly in the video linked previously.

```
#This mkdir command assumes you are where you want to make this directory. I was in my freesurfer output directory so you'll want to run something like this first (update as appropriate to match where your freesurfer output directory is):

cd /blue/psb4353c/share/students/jjtanner/Module3/ADNI_bids/derivatives/freesurfer

mkdir fsqc_out

apptainer run -B $PWD:/in -B $PWD/fsqc_out:/out /blue/psb4353c/share/data/neurotools/fsqc.sif --subjects_dir /in --subjects sub-6303 sub-6367 --output_dir /out --skullstrip-html --surfaces-html --screenshots-html --fornix-html

#In the previous command $PWD is a variable that prints (calls) your current directory. Only use this if you are in the directory where the data are. Otherwise put in the full path (usually safer). Something like: apptainer run -B /blue/psb4353c/share/students/jjtanner/Module3/ADNI_bids/derivatives/freesurfer:/in

#Pay attention to spaces in the apptainer command. There are places where there are no spaces. Also, pay attention to the dashes. Some of them are single and some are double.
```
**Important**: If you receive an error like this when trying to run the fsqc.sif container, you either have an incomplete FreeSurfer processing or your lh.pial and rh.pial files are named something different.

```
[WARNING: warnings.py:  109]: /app/fsqc/fsqc/fsqcMain.py:1203: UserWarning: Could not find /in/sub-6303/surf/lh.pial for subject sub-6303
  warnings.warn(
```
In that case, rename the 4 files. In my case (update paths as needed), it was like this:
```
cd /blue/psb4353c/share/students/jjtanner/Module3/ADNI_bids/derivatives/freesurfer/sub-6303/surf/
mv lh.pial.T1 lh.pial
mv rh.pial.T1 rh.pial
cd /blue/psb4353c/share/students/jjtanner/Module3/ADNI_bids/derivatives/freesurfer/sub-6367/surf/
mv lh.pial.T1 lh.pial
mv rh.pial.T1 rh.pial
```

# Assessing Structural MRI Image Quality with CAT12

**If you follow along with the video [https://youtu.be/Ws_hHB8We4A?si=f8ZXF8q3-asGkfpv](https://youtu.be/Ws_hHB8We4A?si=f8ZXF8q3-asGkfpv)
, update paths accordingly. Also, do Step 1 below first.**

This tutorial covers how to assess T1-weighted image quality using the CAT12 toolbox. This process runs on MATLAB using SPM12 (Statistical Parametric Mapping) and should be performed on NIfTI files that have been converted from DICOMs. You can run this pipeline either in parallel with FreeSurfer or prior to it, using the output to decide if the data quality is sufficient for further processing.

## Step 1: File Preparation in HiPerGator
Set up your directory structure and copy your NIfTI files to be processed.

1. Navigate to your user directory: `/blue/psb4353c/$USER` or `/blue/psb4353c/share/students/$USER`, and go into your BIDS folder.
2. Create a new directory named `CAT12` inside your `derivatives` folder (e.g., `derivatives/CAT12`). This will serve as both your input and output directory.
3. Locate the original T1 NIfTI files for the participants you want to process. 
4. **Copy** (do not move) these NIfTI files into the newly created `CAT12` folder. You can do this through the file explorer GUI or using the `cp` command in the terminal. *Note: You do not need the associated JSON files for this step.*

## Step 2: Launching MATLAB
CAT12 requires significant computational resources, so we will request burst access for this job.

1. Return to the HiPerGator OnDemand dashboard.
2. Go to **Interactive Apps** and select **MATLAB**.
3. Configure your session with the following settings:
   * **MATLAB Version:** R2025b
   * **CPU Cores:** 6
   * **RAM:** 24 GB
   * **Account:** Class account
   * **QoS / Burst Access:** Use the `-b` flag (Burst access prevents using up the dedicated class cores)
   * **Time:** 8 hours
   * **Partition:** Default
4. Click **Launch** and wait for the resources to become available (this may take a few minutes due to burst access). Once ready, click to launch the MATLAB interface. If using 2025b, it takes up to a few minutes to launch and be fully ready to interact with. Be patient during this time. Once the "Initializing" is no longer showing up in the lower left of the Matlab window, you are ready to proceed.

## Step 3: Setting Up SPM12 and CAT12 Paths
To use CAT12, MATLAB needs to know where the SPM12 software is located.

1. Once MATLAB is open, click **Set Path** in the top menu, then click **Add Folder**.
2. Navigate to the root directory `/`, then follow the path to: `/blue/psb4353c/share/data/neurotools/`. If you cannot see this location, click on the Applications menu in the top left corner of the Matlab window, click on Xfce Terminal, type `cd /blue/psb4353c` and then press enter/return. In the MATLAB Set Path window, try to navigate again to /blue/psb4353c/share/data/neurotools/
3. Select the `spm12` folder to add it to your path.
4. Click `Apply` and then `Okay` to close that window.

You will be able to use SPM but will likely need to add the path to it again if you start a new MATLAB session. If you requested the 8 hours suggested above, this step will complete before that time limit.

## Step 3 Alternative: Errors with SPM
If you type spm and there is an error opening the software, go back to Step 3 and make sure you added the spm12 directory to the Matlab path and saved it. If everything looks good there and you still cannot open SPM12, try this instead.

### Use a private software installation only if the instructor directs you to

First check the MATLAB path with the instructor. A path or permissions error usually should be fixed in the shared installation, rather than creating a full software copy for every student. If a private installation is needed, create it once and reuse it for Modules 4, 7, and 9. Do not copy software into each module.

1. Log into the HiPerGator OnDemand service via your web browser.
2. Open a Terminal session.
3. If instructed to install a private copy, paste this block into the Terminal. It extracts directly from the shared archives and stops if your `neurotools` folder already exists. If it stops, inspect that folder with the instructor instead of installing another copy.

    ```bash
    bash <<'BASH'
    set -euo pipefail
    base=/blue/psb4353c/$USER/neurotools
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
4. Now go back to Step 3 above and add this to the Matlab path if that's where you copied and extracted the files: /blue/psb4353c/{YOUR_GATORLINK}/neurotools/spm12
5. Remove the /blue/psb4353c/share/data/neurotools/spm12 path.
6. If using MATLAB 2025b, see 4. under Step 3. Otherwise, if using an older version of MATLAB, click **Save**. If MATLAB prompts you with a warning asking if you want to save in a new location, click **OK** and then **Save** into your home directory `~/` or into `/blue/psb4353c/$USER`. Close the path window.
7. Proceed with Steps 4 and 5.

## Step 4: Running the CAT12 Pipeline
1. In the MATLAB Command Window, type `spm` (all lowercase) and press Enter.
2. When the SPM menu appears, click on **PET & VBM**. SPM12 will initialize in the background.
3. In the new SPM12 window, click the **Toolbox** dropdown menu and select **cat12**.
4. Click on **Segment**. The Batch Editor window will open.
5. In the Batch Editor, you will see a setting showing the job will split into separate processes based on your requested cores (e.g., 6). 
6. Under the **Volumes** section, double-click to specify your files.
7. Navigate to your `/blue/psb4353c/share/students/$USER/.../derivatives/CAT12` directory. This could instead be `/blue/psb4353c/$USER/.../derivatives/CAT12`. Make sure you are where you have the data!
8. Select the T1 NIfTI files you copied earlier (Shift-click to select multiple) and click **Done**.
9. *(Optional but recommended)* Scroll down to the Atlas settings and change **Atlas: Hammers - Free Academic Use** to **Yes**.
10. Leave all other settings as default. 
11. Click the green **Play** button (Run Batch) at the top of the window to start processing.

## Step 5: Monitoring and Reviewing Results
1. The processing will begin, utilizing the cores you requested (e.g., 3 cores per participant if running 2 brains). 
2. This process takes approximately 50 to 60 minutes per brain. You can safely close your browser tab, leave the job running, and return later to check the progress via the MATLAB output logs.
3. **Once the job finishes successfully**, close MATLAB. **Closing MATLAB will automatically kill the active HiPerGator session and free up resources.**
4. To view your visual reports, log on to ood.rc.ufl.edu.
5. Navigate back to your `derivatives/CAT12` folder using the file menu (not in a terminal or HiPerGator Desktop session). You will see four new folders generated by the pipeline: `mri`, `report`, `label`, and `surf`.
6. Open the `report` folder. You can download and open the generated PDF or JPEG file directly to your computer to view them.

### Interpreting the CAT12 Report
The generated visual report contains several important metrics that can be used as covariates in your research analyses:
* **Image Quality Rating (IQR):** A weighted average score of the scan's overall quality.
* **Euler Number:** Another helpful metric for assessing image quality.
* **Tissue Volumes:** The relative percentages and volumes of Gray Matter, White Matter, and Cerebrospinal Fluid (CSF) compared to total head size. High CSF percentages (e.g., 34% vs 23%) and enlarged ventricles can indicate atrophy, older age, or conditions like dementia.
* **Cortical Thickness:** Measurements of the overall thickness of the cortex (e.g., 2.34mm vs 2.16mm) alongside visual thickness maps.

**For the homework, submit the PDF or JPEG of the image quality report**

# Preparing for 3D Printing

This is more for fun, but will give you additional experience with scripting and working with FreeSurfer output. You only need to prepare one brain for the homework.

**The updated exporter reads your completed FreeSurfer subject directly. You do not need to run `fsqc.sif`, BrainPrint `--shape`, or the old print-preparation container for this step.** You still need to complete the FSQC quality-assessment exercise above and submit its reports.

The exporter uses `mri/orig.mgz`, `mri/aseg.mgz`, and the two cortical surfaces in `surf`. It accepts either `lh.pial`/`rh.pial` or `lh.pial.T1`/`rh.pial.T1`. You do not need to rename those files for printing. If you copied a subject with symbolic links, make sure their target files are included and resolve within the mounted subjects directory. FreeSurfer processing must be complete; the original T1 image by itself is not enough.

Use the FreeSurfer subject you already created in Module 3. **Do not copy the subject into Module 4 or create another FreeSurfer reconstruction just for printing.** The input subject is read without modification, and the STL files go into a separate output directory.

## Step 1: Get the updated script

The [exporter, container recipe, and instructions](https://github.com/tannerjared/Neuroimaging-Course/tree/main/tools/freesurfer-to-stl) are in the course repository. The [student batch script](https://github.com/tannerjared/Neuroimaging-Course/blob/main/tools/freesurfer-to-stl/3dprintprep-student.sbatch) is also available there.

On HiPerGator, students use one shared container. **The instructor must finish the [one-time container setup](https://github.com/tannerjared/Neuroimaging-Course/blob/main/tools/freesurfer-to-stl/INSTRUCTOR-SETUP.md) and test a class subject before students submit jobs.** The container includes Python and all required libraries, so you do not need to create a Python environment or load FreeSurfer. If it is missing, ask me rather than installing a separate copy. The shared image used below is `/blue/psb4353c/share/data/neurotools/3dprintprep-direct-1.0.0.sif`.

Copy the small batch script into your own working directory, or save the block below as `3dprintprep-student.sbatch`. Update your email address, username, subject ID, and paths. Pay attention to the names you used in Module 3: `sub-6303` is only an example. Keep the existing account and QoS unless I tell you to change them.

## Step 2: Submit the print-preparation job

Do not run the export on the login node. Submit the script with `sbatch`, or run the exporter inside an allocated interactive compute session.

```bash
#!/bin/bash
#SBATCH --job-name=3dprintprep-student
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=USER@ufl.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=8gb
#SBATCH --time=00:40:00
#SBATCH --account=psb4353c
#SBATCH --qos=psb4353c
#SBATCH --output=3dprintprep_%j.log

set -euo pipefail

# EDIT: Your username, subject IDs, and paths. Also change the email above.
USERNAME="your_username"
SUBJECTS=("sub-6303")  # One brain is enough for the homework.
BASE_DIR="/blue/psb4353c/share/students/${USERNAME}/Module3/ADNI_bids/derivatives/freesurfer"
OUT_DIR="${BASE_DIR}/3dprint-direct"
IMAGE="/blue/psb4353c/share/data/neurotools/3dprintprep-direct-1.0.0.sif"

if [[ "$USERNAME" == "your_username" ]]; then
    echo "STOP: Edit USERNAME, SUBJECTS, BASE_DIR, and the email before submitting."
    exit 1
fi
command -v apptainer >/dev/null || { echo "STOP: Apptainer is not available. Ask the instructor."; exit 1; }
[[ -r "$IMAGE" ]] || { echo "STOP: Shared container is missing: $IMAGE. Ask the instructor."; exit 1; }
[[ -d "$BASE_DIR" ]] || { echo "STOP: Subject directory does not exist: $BASE_DIR"; exit 1; }
[[ ${#SUBJECTS[@]} -gt 0 ]] || { echo "STOP: List at least one subject."; exit 1; }
# Commas and colons are Apptainer bind delimiters; avoid them in these paths.
for path in "$BASE_DIR" "$OUT_DIR"; do
    [[ "$path" != *:* && "$path" != *,* ]] || { echo "STOP: Bind paths cannot contain commas or colons."; exit 1; }
done
THREADS="${SLURM_CPUS_PER_TASK:-2}"
RUN=(apptainer run --cleanenv --containall --pwd /tmp
    --env "OMP_NUM_THREADS=$THREADS,OPENBLAS_NUM_THREADS=$THREADS,MKL_NUM_THREADS=$THREADS"
    --bind "$BASE_DIR:/in:ro")

# Check every input and destination before starting any exports.
for SUBJ in "${SUBJECTS[@]}"; do
    [[ "$SUBJ" != */* && "$SUBJ" != "." && "$SUBJ" != ".." && -n "$SUBJ" ]] || {
        echo "STOP: Invalid subject ID: $SUBJ"; exit 1;
    }
    "${RUN[@]}" "$IMAGE" /in --subject "$SUBJ" --check-input
    if [[ -e "$OUT_DIR/$SUBJ.stl" || -L "$OUT_DIR/$SUBJ.stl" || -e "$OUT_DIR/${SUBJ}_surfaces" || -L "$OUT_DIR/${SUBJ}_surfaces" ]]; then
        echo "STOP: Output for $SUBJ already exists. Review it before choosing a new OUT_DIR."
        exit 1
    fi
done

mkdir -p "$OUT_DIR"
date
for SUBJ in "${SUBJECTS[@]}"; do
    echo "Exporting $SUBJ directly from FreeSurfer..."
    "${RUN[@]}" --bind "$OUT_DIR:/out:rw" "$IMAGE" \
        /in "/out/$SUBJ.stl" --subject "$SUBJ"
done
echo "Finished. Check $OUT_DIR for your STL files and source manifests."
date
```

From the directory where you saved your edited script:

```bash
bash -n 3dprintprep-student.sbatch
sbatch 3dprintprep-student.sbatch
squeue -u "$USER"
```

`bash -n` checks shell syntax; it does not run the export. After submission, check `3dprintprep_JOBID.log`, replacing `JOBID` with the job number printed by `sbatch`. Wait for the job to finish and check the log before resubmitting. The script stops if input files or the shared software are missing, or if outputs already exist. If it stops, read the message and inspect the existing files rather than repeatedly submitting it.

## Step 3: Find and inspect your STL

With the example settings, your final model is:

```text
/blue/psb4353c/share/students/YOUR_GATORLINK/Module3/ADNI_bids/derivatives/freesurfer/3dprint-direct/sub-6303.stl
```

The adjacent `sub-6303_surfaces` folder contains individual and combined components, versions before and after smoothing, and `source_manifest.json`. The manifest records the input files, coordinate transform, included structures, and checks of the saved meshes. Keep it with your output. `cortex.stl` in that folder preserves the original cortical surface geometry before print smoothing.

The whole-brain model includes cortex, cerebellum, brainstem, and selected non-cortical structures. Generic CSF and ventricles are excluded. The meshes stay aligned at their original size in millimetres, with no triangle reduction. The exporter applies the documented smoothing settings and checks that the final surfaces are closed and consistently wound.

Open the STL in ParaView on HiPerGator or download it to your own computer for viewing in a 3D-modeling program or slicer. Check that it looks reasonable. A completed export does not guarantee a successful print: the model contains multiple anatomical shells, and you still need to check for intersections, choose an orientation, and set supports in your slicer.

## Using the exporter on your own computer

You can use the same exporter with any completed, compatible FreeSurfer subject. You do not need FreeSurfer installed on the computer doing the export. Download the [course repository ZIP](https://github.com/tannerjared/Neuroimaging-Course/archive/refs/heads/main.zip), extract it, and open a terminal in `tools/freesurfer-to-stl`. Keep `3Dprintprep.py` and `subject_input.py` together. With Python 3.12 installed, the macOS/Linux commands are:

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python 3Dprintprep.py "/path/to/subject01" "/path/to/exports/subject01.stl"
```

Replace both paths. Put output outside the source subject folder. On Windows, use `py -3.12 -m venv .venv` and `.\.venv\Scripts\python.exe` in place of `.venv/bin/python`. The [README](https://github.com/tannerjared/Neuroimaging-Course/blob/main/tools/freesurfer-to-stl/README.md) has input checks, output details, and validation limits. The Linux container has been tested locally; SIF conversion and the shared HiPerGator image still need the instructor's cluster test. The README also explains how to use Docker on your own computer instead of installing Python packages.

The [older print-preparation video](https://youtu.be/ROm5F_075ac) shows the former FSQC/BrainPrint workflow. Follow the written instructions above for the updated workflow.

# What you submit
The goal will be to use two semi-automated software packages to run quality assessment on T1 NIfTI files and on FreeSurfer processed images.

What you submit

1. The fsqc-results.html and fsqc-results.csv files in the fsqc output directory you created.
2. The two .jpg or .pdf reports from the CAT12 processing (this processing is run on the original T1 NIfTI images and not any FreeSurfer-processed ones). These should be in your CAT12 output directory you created within the report subdirectory.
3. You only need to do the 3D printing preparation on one brain. If you ran a script, submit the .log file and/or a screenshot of the open .stl file (in Paraview on HiPerGator or, you can download the file and open in Preview on a Mac or 3D Viewer or similar on Windows).
