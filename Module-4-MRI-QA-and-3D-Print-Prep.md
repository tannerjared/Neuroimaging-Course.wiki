> **Storage:** Reuse the FreeSurfer subjects you already created in Module3. Do not copy the whole Module3 or Module4 folder. Run the shared `.sif` containers from their existing paths. CAT12 needs only the two T1 images copied into your own CAT12 working folder, once. See [Managing course storage](Managing-course-storage).

**Everything you need is written on this page.** The optional videos are listed at the end.

This module has four parts: look at your FreeSurfer results in Freeview; check their quality with FSQC; check the quality of the original scans with CAT12; and turn one brain into a file for 3D printing.

# View FreeSurfer Output

Freeview is FreeSurfer's viewer. It needs a graphical desktop, so you run it in a HiPerGator Desktop session:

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

The command has two parts. After `-v` come the image **volumes** to load (the T1 image and the skull-stripped brain). After `-f` come the **surfaces**, each with a line color. The backslash at the end of a line means "the command continues on the next line"; paste all three lines together.

The blue line is the boundary between white and gray matter; the red line is the outer surface of the cortex. Cortical thickness is the distance between them. Move through the slices (Page Up and Page Down, or the up and down arrow keys) and check that the red line follows the edge of the brain and does not include skull or membrane.

![Screenshot of Freeview with one of the class subjects. Four views are shown: three slices through the brain with the white surface drawn in blue and the pial surface in red, and a 3D view of the cortex. At the left is the layer panel listing the volumes brainmask and T1 and the four surfaces, each with a checkbox, and below it the settings of the selected layer. A row of buttons across the top sets the layout and the view. A panel at the bottom gives the coordinates and values at the point clicked.](images/m4-freeview-volume.jpg)

Freeview may open with four views at once, as in the picture, or with one.

**Finding your way around Freeview:**

| To do this | Do this |
| --- | --- |
| Move to the next or previous slice | Page Up or Page Down, or the up and down arrow keys |
| Zoom in or out | Scroll with the mouse wheel or trackpad |
| Slide the image around when zoomed in | Hold the middle mouse button (press the scroll wheel) and drag |
| Look from the side, the front or the top | The three buttons in the toolbar with small pictures of a head seen from the side, the front and the top (sagittal, coronal, axial) |
| See the surfaces as 3D objects | The button beside those three, with a picture of a whole head (3D); then drag with the left button to turn the brain |
| See one view large, or four at once | The layout buttons in the toolbar, to the left of the view buttons (one square, or a square divided in four) |
| Hide or show an image or a surface | The checkbox beside its name in the layer panel at the left |
| See through the top image to the one below | Click the image's name in the layer panel, then move its **Opacity** slider |
| Read the value at a point | Click the point; the panel under the view shows its coordinates and the value in each image |
| Start over if the view is lost | **View** menu, then **Reset View** |

Try this: uncheck `brainmask` in the layer panel to see the T1 image with the skull still on, then check it again. The difference is what FreeSurfer's skull stripping removed.

To look at the other subject, close Freeview and run the command again with `sub-6367` in place of `sub-6303` (six places).

### Copying and pasting into HiPerGator Desktop

The desktop runs inside your browser and has its own clipboard, separate from your computer's. Text you copy on your computer has to be handed across:

1. Copy the text on your own computer as usual.
2. At the left edge of the desktop's browser window is a small tab with an arrow. Click it to slide out a control bar, then click the **clipboard** icon (the second one down).
3. Click in the clipboard box that appears and paste (Ctrl+V, or Command+V on a Mac). The text is now on the desktop's clipboard. Click the tab again to hide the bar.
4. Click in the terminal on the desktop and paste with **Ctrl+Shift+V**, or right-click and choose **Paste**. (Plain Ctrl+V does not paste in a Linux terminal.)

![Screenshot of the control bar at the left edge of the HiPerGator Desktop window, with the clipboard icon selected and the Clipboard box open beside it, holding the pasted text module load freesurfer/7.4.1.](images/m4-desktop-clipboard.jpg)

To copy *out of* the desktop, do the reverse: select the text in the terminal, copy it with **Ctrl+Shift+C**, open the clipboard box, and copy the text from the box with your computer's usual shortcut.

If you would rather not use the clipboard, you can avoid pasting altogether: save the commands in a text file with the Open OnDemand **Files** editor (as in Module 3) and run the file with `bash filename.sh` in the desktop's terminal.

# FreeSurfer Quality Assessment

There are many ways to assess the quality of FreeSurfer outputs. These would only be a small part of that assessment. We will not cover editing and reprocessing files, although that might need to be done in some instances. There are fairly standardized methods for doing that but we won't cover them.

What we will do for quality assessment is use two semi-automated tools to provide a way to view the images and outputs. These will also provide some metrics of quality that can be considered in analyses.

Doing the first tutorial requires you to have completed the two recon-all commands. Some students had issues with running out of memory. Rather than keeping trying over and over, I've made the two processed brains available to students who need these. Copy only a missing subject that you need, once, into your existing `Module3/ADNI_bids/derivatives/freesurfer` directory. Do not merge it into a partial subject directory; ask me to help resolve that first. These must be private copies because the steps below may rename surface files.

The processed brains are in `/blue/psb4353c/share/data/Module4`

Again, only copy those if your processing for Module 3 failed and I already gave you credit for it.

The two tools are **FSQC**, which checks FreeSurfer's results (this section), and **CAT12**, which checks the original T1 images (the next section).

## Running FSQC

FSQC reads your finished FreeSurfer subjects and writes a web page of pictures (the skull strip, the surfaces on a set of slices, and more) and a table of quality numbers, so that you can check many brains quickly without opening each one in Freeview. It is run from a container, like the tools in later modules.

The commands below assume you are in your FreeSurfer output directory, where `recon-all` saved the processed subjects. Change the subject names to match what you called yours in Module 3 (for example `011_S_6303` rather than `sub-6303`), and **change the paths if your data are somewhere else**.

Do not run this on the login node. Use the terminal in your HiPerGator Desktop session, or start an `srun` session with 8 GB of memory (see [Getting a compute session on HiPerGator](Getting-a-compute-session-on-HiPerGator)).

To paste the commands into HiPerGator Desktop, see "Copying and pasting into HiPerGator Desktop" above.

```
#This mkdir command assumes you are where you want to make this directory. I was in my freesurfer output directory so you'll want to run something like this first (update as appropriate to match where your freesurfer output directory is):

cd /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer

mkdir fsqc_out

apptainer run -B $PWD:/in -B $PWD/fsqc_out:/out /blue/psb4353c/share/data/neurotools/fsqc.sif --subjects_dir /in --subjects sub-6303 sub-6367 --output_dir /out --skullstrip-html --surfaces-html --screenshots-html --fornix-html

#In the previous command $PWD is a variable that holds the path of your current directory. Only use this if you are in the directory where the data are. Otherwise put in the full path (usually safer). Something like: apptainer run -B /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer:/in

#Pay attention to spaces in the apptainer command. There are places where there are no spaces. Also, pay attention to the dashes. Some of them are single and some are double.
```

What the parts of the `apptainer` command mean:

| Part | Meaning |
| --- | --- |
| `apptainer run ... fsqc.sif` | Run the FSQC container |
| `-B $PWD:/in` | Make the folder you are in visible inside the container under the name `/in` |
| `-B $PWD/fsqc_out:/out` | Make your new `fsqc_out` folder visible inside the container as `/out` |
| `--subjects_dir /in` | The FreeSurfer subjects are in `/in` |
| `--subjects sub-6303 sub-6367` | The subjects to check, separated by spaces |
| `--output_dir /out` | Write the results to `/out`, which is your `fsqc_out` folder |
| `--skullstrip-html`, `--surfaces-html`, `--screenshots-html`, `--fornix-html` | Which sets of pictures to add to the web page |

FSQC prints messages while it works. Wait until the prompt comes back; for the two class subjects this took about two minutes in the instructor's test. **Check:** `ls fsqc_out` should list `fsqc-results.html` and `fsqc-results.csv`, along with folders of pictures.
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

FSQC's pictures are ordinary image files, and its report, `fsqc-results.html`, is a web page that shows them all together. There are two ways to look at them.

**In your browser, one picture at a time.** On the Open OnDemand dashboard, choose **Files**, then go to your `fsqc_out` folder (click **Change directory** and paste the path, or click down through the folders).

![Screenshot of the Open OnDemand Files page showing the fsqc_out folder. It lists six folders, named fornix, metrics, screenshots, skullstrip, status and surfaces, and three files: fsqc-results.csv, fsqc-results.html and logfile.txt.](images/m4-ood-files-fsqc.jpg)

*The `fsqc_out` folder in the Files view.*

Open a picture folder, then the folder with the subject's name, then click the `.png` file. For example `screenshots` → `sub-6303` → `sub-6303.png`. The picture opens in the browser.

**Do not click `fsqc-results.html` here.** The Files view shows a web page's code as plain text instead of the page, so you would see lines beginning with `<html>` and `<img src=...>`. That is not an error in your results.

**As one report, on your own computer.** In the Files view, go up one level, tick the box beside `fsqc_out`, and click **Download**. Unzip the download and open `fsqc-results.html` from inside it. The report finds its pictures in the folders beside it, which is why you download the whole folder and not the one file.

For each subject, look at:

- **Screenshots** (the `screenshots` folder): FreeSurfer's labeling of the deep structures in color, with the two cortical surfaces drawn as lines, on four views of the brain.

  ![FSQC screenshot picture for subject sub-6303 on a black background: two side views, one view from the front and one from above. The white matter is light, deep structures such as the ventricles, thalamus and cerebellum are filled with different colors, a yellow line follows the boundary between white and gray matter, and a red line follows the outer surface of the cortex.](images/m4-fsqc-screenshot.jpg)

  *`screenshots/sub-6303/sub-6303.png` for the class subject. The yellow line is the white surface (where white matter meets gray matter) and the red line is the pial surface (the outside of the cortex). On a good result the two lines follow the folds closely and the cortex lies between them all the way round.*

- **Skull strip** (the `skullstrip` folder): the blue area is what FreeSurfer kept as brain. It should cover the whole brain, with no skull or eye included and no brain cut off.

  ![FSQC skull strip picture for subject sub-6303: four views of the head in gray with the brain covered by a see-through blue area. The blue covers the cerebrum, cerebellum and brainstem and stops at the inside of the skull.](images/m4-fsqc-skullstrip.jpg)

  *`skullstrip/sub-6303/sub-6303.png`. Look along the edge of the blue area: here it stays inside the skull and leaves out the eyes.*

- **Surfaces** (the `surfaces` folder): each hemisphere's pial and inflated surface seen from several directions. Look for holes, spikes, or parts that are clearly missing.
- **Holes and defects** (in `fsqc-results.csv`, columns `holes_lh`, `holes_rh`, `defects_lh`, `defects_rh`): counts of topological errors in the first-pass surface of each hemisphere. More defects usually mean more motion or noise in the scan.
- **Signal-to-noise columns** (`wm_snr_orig`, `gm_snr_orig`, `wm_snr_norm`, `gm_snr_norm`): higher is better; compare your two subjects with each other.

`fsqc-results.csv` has one row per subject. The Files view shows it as text; to see it in the terminal, use `cat fsqc_out/fsqc-results.csv`. Its other columns are `cc_size` (the relative size of the corpus callosum), `topo_lh` and `topo_rh` (how long FreeSurfer spent repairing each surface), `con_snr_lh` and `con_snr_rh` (the contrast between gray and white matter), and `rot_tal_x`, `rot_tal_y`, `rot_tal_z` (how far the head was rotated from the standard position).

<!-- INSTRUCTOR: run on 2026-12-24 with the class fsqc.sif on the archive copies of sub-6303 and sub-6367 (Module4 folder), output in /blue/jjtanner/wiki_shots/fsqc_out. Checked in Open OnDemand: fsqc-results.html is served as text/plain, so it shows as code; the .png files open as pictures. Not checked: the Download button on a folder (it should give a .zip), and the short descriptions of the cc_size, topo, con_snr and rot_tal columns, which follow the FSQC documentation from memory rather than a source I read today. -->

# Assessing Structural MRI Image Quality with CAT12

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
2. When the SPM menu appears, click on **PET & VBM**. SPM12 will initialize in the background. Three windows open: **SPM12: Menu** (the one with the buttons), a gray window, and **SPM12: Graphics**.
3. In the **SPM12: Menu** window, click the **Toolbox:** dropdown menu (lower left) and select **cat12**. If the list does not open on the first click, the click only brought the window to the front; click again.

   ![Screenshot of the SPM12 Menu window, titled SPM12 (7771): Menu and labeled SPM for PET and VBM. The upper part has buttons such as Realign, Coregister, Normalise, Smooth, Segment, Basic models, Review, Estimate, Bayesian and Results. In the lower part the Toolbox menu is open and lists DAiSS, DEM, FieldMap, MEEGtools and cat12.](images/m4-spm-toolbox-menu.jpg)

   *The Toolbox menu in the SPM12 Menu window. `cat12` is the last entry.*

   The **cat12** window opens, and a help page and a poster appear in two other windows; you can ignore those.

   ![Screenshot of the cat12 window, headed Computational Anatomy Toolbox. Under Preprocessing are the buttons Segment, Segment Longitudinal, Volume Tools, ROI Tools, Surface Tools, Surface Calculator, Resamp. and Smooth Surf. and Display Surfaces. Under Statistical Analysis are Data Quality, TFCE, Basic Models, Estimate (Surface) Models, ROI Analysis and Get TIV. Under Result Presentation are Transf. SPM Maps and View Results. Under Tools are Help, Updates/Add-Ons, Quick Start Guide and Switch to Expert Mode.](images/m4-cat12-window.jpg)

   *The cat12 window (CAT12.9). **Segment** is at the top left. You will use **Get TIV** and **Basic Models** from this same window in Module 7.*

4. Click on **Segment**. The Batch Editor window will open with one module, **CAT12: Segmentation**.
5. In the Batch Editor, find the setting **Split job into separate processes**. It should show the number of cores you requested (6).
6. Click the **Volumes** line (it is marked `<-X`, meaning "nothing chosen yet"), then click the **Specify...** button below the list. The SPM file selector opens, titled **Volumes**.
7. Navigate to your CAT12 folder: click in the **Dir** box at the top of the file selector, type the path with your actual Gatorlink ID, and press Enter: `/blue/psb4353c/share/students/YOUR_GATORLINK/Module3/ADNI_bids/derivatives/CAT12`. Make sure you are where you have the data! (You can also get there by clicking folder names in the list at the left: one click opens a folder, and `..` goes up one level.)
8. The two T1 NIfTI files you copied earlier appear in the list of files at the right. Click each one; it moves to the list of selected files at the bottom, and the line above that list counts them ("Selected 2/[1-...] files"). When both are there, click **Done**.

   ![Screenshot of the SPM file selector, titled Volumes. The Dir, Up and Prev boxes at the top show a path ending in derivatives/CAT12. The list at the left holds only two dots. The list at the right holds two files, sub-6303_ses-01_T1w.nii.gz and sub-6367_ses-01_T1w.nii.gz. Below are the buttons with a question mark, Ed, Rec and Done, the Filter box, and a line saying that 0 files are selected.](images/m4-cat12-file-selector.jpg)

   *The file selector in the CAT12 folder, before any file is clicked. The two compressed images (`.nii.gz`) are listed at the right; CAT12 reads them directly.*

9. *(Optional but recommended)* Scroll down the list of settings to **Process Volume ROIs**, then **Atlases**, and change the line **hammers (free academic use)** from **No** to **Yes**: click the line, click **Specify...**, and choose **Yes**.
10. Leave all other settings as default.
11. The **Volumes** line now says `2 files`, and the arrow at the top left of the window has turned green. Click that green **Play** button (Run Batch) to start processing.

    ![Screenshot of the Batch Editor. The Module List at the left holds CAT12: Segmentation. At the right, the first settings are Volumes, 2 files, and Split job into separate processes, 2, followed by Options for initial SPM12 preprocessing and Extended options for CAT12 preprocessing. Under Current Item: Volumes the two selected file paths are listed. Below is the Specify button and a help box that explains the selected setting. In the toolbar, the Run arrow is green.](images/m4-cat12-batch.jpg)

    *The Batch Editor ready to run. (This picture is from a test session with 2 cores, so "Split job into separate processes" shows 2; yours should show 6.) The box at the bottom explains whichever setting is selected.*

## Step 5: Monitoring and Reviewing Results
1. Processing begins. CAT12 starts one background process per brain, so your two brains run at the same time, and the main MATLAB window may look idle while they work. MATLAB shows this:

   ![Screenshot of the MATLAB window just after the batch was started. The Command Window at the bottom reads Running job 1 with the path of the first image and Check catlog_main_20261224_143632_log01.txt for logging information, then the same for job 2 and log02. Above it, the MATLAB Editor has opened the two log files as tabs; the one in front shows the MATLAB start-up banner and the line CAT parallel processing with MATLAB PID.](images/m4-cat12-running.jpg)

   *Just after pressing Play. The Command Window names one log file per brain, `catlog_main_DATE_TIME_log01.txt` and `..._log02.txt`, and MATLAB opens both in its Editor. They are saved in MATLAB's current folder (the path shown in the address bar under the toolbar). The `>>` prompt returning does **not** mean the work is finished: the brains are being processed in the background, and the progress is written to those two log files.*

   <!-- INSTRUCTOR: in the test of 2026-12-24 (2 cores, 2 processes, surface estimation on) both brains had finished the volume stage and were on their second and first hemisphere 24 minutes after the start. The run was not watched to the end, so the "50 to 60 minutes" below is unconfirmed, and the report files were not seen. The test output is in /blue/jjtanner/wiki_shots/Module3/ADNI_bids/derivatives/CAT12. -->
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

One short job turns a finished FreeSurfer subject into an STL file, the format 3D printers and slicers read. The job runs the class print-preparation container (`3dprintprep-2.0.0.sif`), which reads your FreeSurfer subject directly. It:

- joins the left and right cortical (pial) surfaces and smooths them;
- builds one surface around the cerebellum, brainstem, corpus callosum and deep structures (thalamus, caudate, putamen, accumbens, pallidum, hippocampus, amygdala and ventral diencephalon) from the `aseg` segmentation, and smooths it;
- merges the two parts into one whole-brain model.

The ventricles and CSF are left out on purpose: including them wraps an unwanted shell around the brain.

**Before you start**

- Use a FreeSurfer subject you already finished in Module 3. Do not copy the subject into Module 4 or run FreeSurfer again for this.
- The job reads four files from the subject: `mri/orig.mgz`, `mri/aseg.mgz`, and the two cortical surfaces in `surf`. It accepts either `lh.pial` and `rh.pial` or `lh.pial.T1` and `rh.pial.T1`, so you do not need to rename or copy anything for this part.
- Your subject is opened read-only. Nothing in it is changed, and the results go into a separate folder named `3dprint`.

## Step 1: Save the job script

Save the block below as `3dprep.sh` in your own Module 3 folder (or anywhere in your student directory). **Change your email address and the three lines in the marked box.** Pay attention to the names you used in Module 3: `sub-6303` is only an example. Keep the account and QoS unless I tell you to change them.

```bash
#!/bin/bash
#SBATCH --job-name=3dprintprep
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=YOUR_GATORLINK@ufl.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=4gb
#SBATCH --time=00:15:00
#SBATCH --account=psb4353c
#SBATCH --qos=psb4353c
#SBATCH --output=3dprintprep_%j.log

pwd; hostname; date

# ====================== EDIT THESE THREE LINES (and the email address above) ======================
# 1. Your GatorLink ID
USERNAME="your_username"
# 2. The subject to prepare. One brain is enough.
SUBJECT="sub-6303"
# 3. The folder that holds your FreeSurfer subjects
BASE_DIR="/blue/psb4353c/share/students/${USERNAME}/Module3/ADNI_bids/derivatives/freesurfer"
# ==================================================================================================

IMAGE="/blue/psb4353c/share/data/neurotools/3dprintprep-2.0.0.sif"
OUT_DIR="${BASE_DIR}/3dprint"

if [ "$USERNAME" = "your_username" ]; then
    echo "STOP: Edit USERNAME, SUBJECT and BASE_DIR, and the email address, before submitting."
    exit 1
fi
if [ ! -r "$IMAGE" ]; then
    echo "STOP: The class container is missing: $IMAGE. Ask the instructor."
    exit 1
fi
if [ ! -d "$BASE_DIR/$SUBJECT" ]; then
    echo "STOP: Could not find $BASE_DIR/$SUBJECT. Check USERNAME, SUBJECT and BASE_DIR."
    exit 1
fi
if [ -e "$OUT_DIR/$SUBJECT.stl" ]; then
    echo "STOP: $OUT_DIR/$SUBJECT.stl already exists. Look at it before running this again."
    exit 1
fi

echo "Checking that $SUBJECT has the files the export needs..."
if ! apptainer run --cleanenv --containall --pwd /tmp \
    --bind "$BASE_DIR:/in:ro" \
    "$IMAGE" /in --subject "$SUBJECT" --check-input; then
    echo "STOP: The check failed. Read the message above; it names what is missing."
    exit 1
fi

mkdir -p "$OUT_DIR"
echo "Building the STL model for $SUBJECT..."
apptainer run --cleanenv --containall --pwd /tmp \
    --bind "$BASE_DIR:/in:ro" \
    --bind "$OUT_DIR:/out:rw" \
    "$IMAGE" /in "/out/$SUBJECT.stl" --subject "$SUBJECT"

if [ ! -s "$OUT_DIR/$SUBJECT.stl" ]; then
    echo "STOP: $OUT_DIR/$SUBJECT.stl was not created. Read the messages above."
    exit 1
fi
echo "Finished. Your model is $OUT_DIR/$SUBJECT.stl"
date
```

<!-- INSTRUCTOR: this uses jjtanner/3dprintprep:2.0.0 (Docker Hub), which reads a FreeSurfer subject directly; FSQC is no longer part of the print step. The apptainer options are the ones in the 3DprintfromFreeSurfer README. Checked on 2026-12-23: the 2.0.0 source code exported the class subject Module4/sub-6303 from a read-only folder in 12 seconds with a peak of 1.1 GB of memory (a Linux test machine, not HiPerGator and not the container), and all saved surfaces were closed. This script's control flow ran with a stand-in for apptainer. Not checked: the container itself under Apptainer on HiPerGator. Build neurotools/3dprintprep-2.0.0.sif and run one class subject before students do; build_3dprintprep_sif.sh does both. -->

## Step 2: Submit the job

Do not run this on the login node. From the folder where you saved the script:

```bash
sbatch 3dprep.sh
squeue -u $USER
```

The job is short: the export itself should take about a minute or less, and the time limit is 15 minutes. When it no longer appears in `squeue`, read `3dprintprep_JOBID.log` (the number is the one `sbatch` printed). The last lines should say `Finished` and name your STL file. If the log says `STOP`, read that line: it tells you what to fix. Do not resubmit until you have read the log.

## Step 3: Find and inspect your model

With the example settings, your model is:

```text
/blue/psb4353c/share/students/YOUR_GATORLINK/Module3/ADNI_bids/derivatives/freesurfer/3dprint/sub-6303.stl
```

Beside it, the folder `sub-6303_surfaces` holds the pieces made along the way:

- `cortex.stl` is the joined cortical surface before smoothing; `cortex_smoothed.stl` is the version used in your model.
- `non-cortex.stl` and `non-cortex_smoothed.stl` are the cerebellum, brainstem and deep structures before and after smoothing. The `aseg.final.*.stl` files are the same structures one group at a time.
- `source_manifest.json` records which input files were used, which structures were found, and the checks made on the saved surfaces.

The model keeps its real size and position in millimeters. Nothing is rescaled or simplified.

Open the STL in ParaView on HiPerGator, or download it and open it on your own computer (Preview on a Mac and 3D Viewer on Windows both work). Check that it looks like a brain: both hemispheres, the cerebellum and the brainstem, with no shell around the outside.

The `sub-6303_surfaces` folder is about 140 MB and the model itself about 35 MB. Keep both until your work is graded; after that only the STL is needed.

A note if you want to print it (not needed for this assignment): the model is several closed surfaces placed together (the two hemispheres and the deeper structures), not one fused solid. They can overlap. Open the model in a slicer, check the preview for missing or disconnected pieces, let the slicer repair it if needed, then choose the scale, how it rests on the print bed, and supports.

## Using the container on your own computer

The same tool is published as a Docker image, [`jjtanner/3dprintprep`](https://hub.docker.com/r/jjtanner/3dprintprep), and its code is at [github.com/tannerjared/3DprintfromFreeSurfer](https://github.com/tannerjared/3DprintfromFreeSurfer). You need a finished FreeSurfer subject folder, but not FreeSurfer itself or its license. From the folder that contains your subject (here `sub-6303`):

```bash
mkdir -p exports
docker run --rm \
  -v "$PWD/sub-6303:/in:ro" \
  -v "$PWD/exports:/out" \
  jjtanner/3dprintprep:2.0.0 /in /out/sub-6303.stl
```

# Optional videos

You do not need any of these. They were recorded in earlier semesters, so their paths, MATLAB version and the way you log in to HiPerGator differ from this page. Where a video and this page disagree, follow this page.

- Viewing FreeSurfer output on HiPerGator (long; 1.5 speed is fine): https://youtu.be/kEZKqIcwIKE
- The two quality-checking methods, FSQC and CAT12: [https://youtu.be/Ws_hHB8We4A?si=f8ZXF8q3-asGkfpv](https://youtu.be/Ws_hHB8We4A?si=f8ZXF8q3-asGkfpv)
- Copying and pasting to and from HiPerGator Desktop: [https://youtu.be/ySCf4VEERMk](https://youtu.be/ySCf4VEERMk)
- [Older print-preparation video](https://youtu.be/ROm5F_075ac). **Do not follow this one:** it shows the former workflow, which needed FSQC first and a different container.

# What you submit
The goal of this module is to use two semi-automated software packages to run quality assessment on T1 NIfTI files and on FreeSurfer processed images.

1. The fsqc-results.html and fsqc-results.csv files in the fsqc output directory you created.
2. The two .jpg or .pdf reports from the CAT12 processing (this processing is run on the original T1 NIfTI images and not any FreeSurfer-processed ones). These should be in your CAT12 output directory you created within the report subdirectory.
3. You only need to do the 3D printing preparation on one brain. If you ran a script, submit the .log file and/or a screenshot of the open .stl file (in Paraview on HiPerGator or, you can download the file and open in Preview on a Mac or 3D Viewer or similar on Windows).

**Understanding check (part of this assignment).** Also complete the **Module 4 understanding check** in Canvas by the same due date. It has five multiple-choice questions on the main ideas of this page and two short answers about your own results, so do it after you have looked at both brains. Keep this page open while you answer, along with both CAT12 reports, your FSQC results and Freeview. The "Check your understanding" questions on this page are practice for it.
