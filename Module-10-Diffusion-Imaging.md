# Module 10: Diffusion Imaging

**Everything you need is written on this page.** The videos listed at the end are optional.

## Background: what diffusion MRI measures

### Water moves, and tissue gets in its way

Water molecules in the brain are in constant random motion, called **diffusion**. How far they get in a given time depends on what surrounds them:

- In **cerebrospinal fluid (CSF)** nothing is in the way, so water spreads quickly and equally in every direction. This is called **isotropic** diffusion.
- In **white matter**, axons run side by side in bundles. Their membranes and myelin block water from moving *across* the bundle, but it can move easily *along* it. Diffusion that is faster in one direction than in others is called **anisotropic** (with one metric we can calculate called fractional anisotropy [FA]).
- **Gray matter** is in between: water is hindered, but about equally in all directions.

So if we can measure how easily water moves in each direction, we learn which way the fibers run at that spot, and something about how tightly packed and intact they are. That is the idea behind diffusion MRI.

![Three panels. Panel A: water spreading equally in all directions in fluid, and mostly along the fibers in a white matter bundle. Panel B: the tensor drawn as a sphere with FA near 0 and as a long ellipsoid with FA near 0.8. Panel C: the color code of a color FA map, with red for left-right, green for front-back and blue for up-down.](images/m10-diffusion-basics.png)

### How the scanner makes an image sensitive to diffusion

For each volume, the scanner switches on a strong extra magnetic field gradient along **one chosen direction**, twice, a short time apart. Water that has moved along that direction between the two pulses loses signal. The result:

- where water moves easily along the chosen direction, the image is **dark**;
- where water barely moves along it, the image stays **bright**.

One volume tells us about one direction, so the scan is repeated with many directions. Two numbers describe each volume, and the scanner saves them in two small text files beside the image:

- the **b-vector** (file ending `.bvec`): the direction of the gradient;
- the **b-value** (file ending `.bval`): how strong the diffusion weighting was, in s/mm². A volume with **b = 0** has no diffusion weighting and looks like an ordinary T2-weighted image. Higher b-values make the image more sensitive to diffusion, and also darker and noisier.

Here are two volumes from the class data, `sub-CON03`, opened in FSLeyes. The first is a b = 0 volume:

![Screenshot of FSLeyes showing the first volume of the main diffusion scan of sub-CON03 in side, front and top views. It looks like a coarse T2-weighted image: the fluid in the ventricles and around the brain is bright, the brain tissue is gray, and the individual voxels are visible as small squares. The Volume box at the lower right reads 0 and the display range at the top reads 0 to 1300.](images/m10-fsleyes-b0.jpg)

*Volume 0 of `sub-CON03_ses-preop_acq-AP_dwi.nii.gz`: b = 0, no diffusion weighting. Fluid is bright. The picture is blocky because the voxels are 2.5 mm, much larger than in a T1 image.*

The second is a volume with b = 2800, the strongest weighting in this scan:

![Screenshot of FSLeyes showing volume 3 of the same scan. The image is much darker and grainier. The fluid is now black, and the brightest parts are bands of white matter, including the arch of the corpus callosum in the side view. The Volume box reads 3 and the display range at the top reads 0 to 250.](images/m10-fsleyes-b2800.jpg)

*Volume 3 of the same file: b = 2800. Two things changed. First, the whole image lost most of its signal: to make anything visible, the top of the display range had to be lowered from 1300 to 250 (the "Max." box at the top). Second, the contrast reversed: fluid, where water moves freely, is now black, and the brightest places are white matter bundles that happen to run **across** this volume's gradient direction, so that their water moved little along it. A volume with a different direction lights up different bundles.*

To look for yourself (optional, in a HiPerGator Desktop terminal): `module load fsl`, then `fsleyes /blue/psb4353c/share/data/Module10/sub-CON03/ses-preop/dwi/sub-CON03_ses-preop_acq-AP_dwi.nii.gz &`. Step through the volumes with the **Volume** box at the lower right. The b-value of each volume is in the `.bval` file beside the image, in the same order: `cat` it to see them.

All the volumes that share one b-value are called a **shell**, because their directions are spread over a sphere. A scan with more than one non-zero b-value is called **multi-shell**. The class data have three shells (see "The data" below).

### From many volumes to one picture: the tensor, FA and MD

The simplest way to summarize all those volumes is the **diffusion tensor** (the "T" in DTI). At each voxel it describes diffusion as an ellipsoid: a ball if water moves equally in all directions, a cigar shape if it moves mostly along one. Several numbers are read off that shape:

| Measure | What it says | Typical pattern |
| --- | --- | --- |
| **Fractional anisotropy (FA)**, from 0 to 1 | How strongly diffusion prefers one direction | Near 0 in CSF, low in gray matter, high (about 0.6 to 0.8) in compact white matter such as the corpus callosum |
| **Mean diffusivity (MD)** | How much water moves overall, whatever the direction | Highest in CSF; rises in tissue when cells or fibers are lost |
| **Principal direction** | The long axis of the ellipsoid | Follows the fibers in a tract |

A **color FA map** shows FA and direction together. Brightness is FA; color is the principal direction:

- **red:** left to right (for example, the corpus callosum crossing the midline);
- **green:** front to back (for example, the cingulum and the long association tracts);
- **blue:** up and down (for example, the corticospinal tract through the internal capsule and brainstem).

**Tractography** goes one step further: starting from a point, it follows the principal direction from voxel to voxel to draw the likely path of a fiber bundle. The lines it draws are a model of pathways, not pictures of real axons.

Two cautions. First, lower FA or higher MD in a white matter region is often read as damage, but it is not specific: a voxel where two healthy tracts cross also has low FA. Second, the tensor can describe only one direction per voxel. That is one reason for multi-shell scans like ours, which support newer models that can separate crossing fibers.

### Why diffusion scans need so much cleaning

Diffusion images are collected with a very fast method (echo-planar imaging) that is sensitive to anything that disturbs the magnetic field, and the scan lasts many minutes. Three problems follow, and this module's pipeline addresses each:

- **Distortion near air:** the image is stretched or squashed near the sinuses and ear canals, mostly at the front and bottom of the brain.
- **Eddy currents:** the strong diffusion gradients induce stray currents in the scanner that shear and stretch each volume slightly differently.
- **Motion:** the head moves between volumes, and sometimes during one.

In this module you run the preprocessing that corrects these. You do not fit a tensor or run tractography; those come after preprocessing and are covered in class.

## This assignment

For this assignment, you will use an automated and containerized pipeline to preprocess diffusion data. [QSIPrep](https://qsiprep.readthedocs.io/en/latest/index.html) is a pipeline developed at the University of Pennsylvania, which has a rich history with MRI development and analyses. 

"Diffusion-weighted magnetic resonance imaging (dMRI) is the primary method for noninvasively studying the organization of white matter in the human brain. Here we introduce QSIPrep, an integrative software platform for the processing of diffusion images that is compatible with nearly all dMRI sampling schemes. Drawing on a diverse set of software suites to capitalize on their complementary strengths, QSIPrep facilitates the implementation of best practices for processing of diffusion images." ([https://www.nature.com/articles/s41592-021-01185-5](https://www.nature.com/articles/s41592-021-01185-5))

QSIPrep does not replace the tools named in the syllabus for this week; it runs them for you. Inside the container it calls MRtrix (denoising, removal of ringing), FSL (TOPUP and Eddy) and ANTs (registration) in the right order.

You will use skills from earlier modules: saving a script in a folder (Module 3), submitting it with `sbatch`, checking it with `squeue`, and reading a log (Modules 2 and 3). If you want a reminder of how to create and save a script file, see "Upload and Fix Format" in [Module 3](Module-3-FreeSurfer-on-HiPerGator).

First, a description of what will happen to the diffusion data.

Think of the QSIPrep container as a highly automated photo-editing and repair shop for your diffusion MRI data. When the raw images come off the scanner, they are naturally noisy, slightly warped, and affected by the participant's movements. This pipeline applies a series of clean-up steps to make the data mathematically sound for studying brain connections.

First, the software tackles noise and basic artifacts. It removes random background static (denoising) and smooths out artificial ripples that can appear near sharp edges, like the boundary between the brain and skull (Gibbs ringing removal). It also evens out the overall "lighting" of the scan so that no part of the brain appears artificially too dark or too bright (bias field correction).

Next, it fixes movement and scanner distortions. MRI scanners use rapidly switching magnetic fields, which creates "eddy currents" that stretch and skew the images. Furthermore, participants inevitably move their heads. The container uses a tool called Eddy to mathematically reverse these distortions and realign the brain frame-by-frame. If it finds a specific slice that is ruined by a sudden jerk, Eddy can discard the bad data and fill in its best estimate of what should have been there (outlier replacement), when the configuration file turns that option on.

The pipeline also performs un-warping. Because the brain sits near air pockets (like your sinuses), the magnetic field bends, causing the nearby brain regions to look squished like a funhouse mirror. The squashing happens along one axis of the image, called the **phase-encoding direction**, and it reverses when the scan is repeated with that direction flipped: what was squashed is now stretched. By combining images acquired with opposite phase-encoding directions (`acq-AP`, front to back, and `acq-PA`, back to front, in the filenames), a tool called TOPUP works out where the true anatomy must lie, halfway between the two, and "un-squishes" the brain back to its true shape.

![Three outlines of a brain seen from above. In the scan with one phase-encoding direction the front of the brain is squashed inward. In the scan with the opposite direction the front is stretched outward. TOPUP combines the two to give the corrected shape in between.](images/m10-topup.png)

The drawing above shows the idea. Here it is in the class data, before any correction:

![Four pictures from FSLeyes in two rows. The top row, labeled acq-AP (main scan), first b=0 volume, shows a side view and a top view of the brain of sub-CON03. The bottom row, labeled acq-PA (short scan), first b=0 volume, shows the same two views from the other scan. In the acq-PA row the brain is longer from front to back, and its front reaches farther forward, than in the acq-AP row.](images/m10-ap-pa-b0.jpg)

*The same person and the same slices in one scanning session: only the phase-encoding direction differs. Compare the front of the brain (right side of the side views, top of the top views) between the two rows. Neither shape is the true one. TOPUP uses the difference between them to work out the shape in between.*

Finally, the software calculates how much the participant moved overall and writes the cleaned data on a tidy, upright 3D grid with uniform 2 mm voxels (set by `acpc:res-2mm` on the `--output-spaces` line of the script). **This grid is aligned to the participant's own anatomy** (their T1 image, leveled along the line between two landmarks called the anterior and posterior commissures). It is *not* warped to a template such as MNI, so each person's brain keeps its own size and shape. The same line of the script also names `MNI152NLin2009cAsym`. That only asks QSIPrep to work out how each brain maps onto the MNI template, for later use; the diffusion images themselves stay in the participant's own space.

## The data

You will process two healthy adult participants, `sub-CON03` and `sub-CON04`. They come from the same public study as your Module 9 data (BTC_preop, OpenNeuro dataset ds001226), so the folder names will look familiar: each participant has one session, `ses-preop`. For each participant there are three images:

- a T1-weighted anatomical image (`anat`);
- the main diffusion scan, `acq-AP` (`dwi`): 102 volumes at 2.5 mm, made up of 6 volumes with no diffusion weighting (b=0) and 96 diffusion-weighted volumes at three strengths, called **shells** (b=700, 1200 and 2800);
- a short scan, `acq-PA` (`dwi`): 2 b=0 volumes acquired with the opposite phase-encoding direction. TOPUP compares these with the b=0 volumes of the main scan to measure the distortion.

## Steps to accomplish

1. **Create your own Module10 output directory; keep the raw data shared.**

   QSIPrep accepts separate input, output, and work directories. We will mount the class Module10 data read-only and save results in your own Module10 directory. There is no need to copy `sub-CON03`, `sub-CON04`, or the container. See [Managing course storage](Managing-course-storage).

   Paste this whole block into your Terminal once. It copies only the small Eddy configuration file needed by the command below. If you already started Module10, reuse your existing directory and inspect its outputs before resubmitting; do not create another copy or delete active work.

   ```bash
   bash <<'BASH'
   set -euo pipefail
   source_dir=/blue/psb4353c/share/data/Module10
   base=/blue/psb4353c/share/students/$USER/Module10
   test -r "$source_dir/derivatives/eddy_params.json"
   test -d "$source_dir/sub-CON03"
   test -d "$source_dir/sub-CON04"
   if [ -e "$base" ] || [ -L "$base" ]; then
       echo "STOP: $base already exists. Reuse your existing workspace."
       exit 1
   fi
   mkdir -p "$(dirname "$base")"
   mkdir "$base"
   mkdir "$base/code" "$base/derivatives" "$base/work"
   cp "$source_dir/derivatives/eddy_params.json" "$base/code/eddy_params.json"
   chmod u+rw "$base/code/eddy_params.json"
   BASH
   ```

2. **Your workspace now contains `code`, `derivatives`, and `work`.**

   Raw subjects stay in the shared directory. `code` holds your scripts and small configuration file; `derivatives` holds results; `work` holds temporary processing files. Each subject gets its own work directory so concurrent jobs do not share temporary files.

3. **Save the script below in your own `code` directory.**

   Use the script on this page rather than an older copy on the class drive. `$USER` is expanded inside the Bash script. Replace the email placeholder yourself: `#SBATCH` directives do not expand `$USER`.

   Here is the script for `sub-CON03`. It uses a GPU to speed up the Eddy step, on the `hpg-turin` partition, so it will take an available GPU there. It might take a little while for your job to start depending on cluster traffic.

   ```bash
   #!/bin/bash
   #SBATCH --time=3:00:00
   #SBATCH --job-name=Module10-CON03_qsiprep
   #SBATCH --output=Module10-CON03_qsiprep_%j.log
   #SBATCH --mem=64GB
   #SBATCH --ntasks=1
   #SBATCH --cpus-per-task=10
   #SBATCH --account=psb4353c
   #SBATCH --qos=psb4353c
   #SBATCH --mail-type=END,FAIL
   #SBATCH --mail-user=YOUR_GATORLINK@ufl.edu
   #SBATCH --partition=hpg-turin
   #SBATCH --gpus=1

   set -euo pipefail
   pwd; hostname; date
   module load cuda gcc/5.2.0

   subject=sub-CON03
   source_dir=/blue/psb4353c/share/data/Module10
   base=/blue/psb4353c/share/students/$USER/Module10
   work_dir="$base/work/$subject"
   test -r "$base/code/eddy_params.json"
   test -d "$source_dir/$subject"
   # Reuse this subject's work directory for an instructor-guided resume.
   # Never run two jobs for the same subject at the same time.
   mkdir -p "$work_dir/tmp" "$base/derivatives"

   apptainer run --cleanenv --containall --nv \
       -B "$source_dir:/in:ro" \
       -B "$base/derivatives:/out" \
       -B "$base/code:/config:ro" \
       -B "$work_dir:/work" \
       -B "$work_dir/tmp:/tmp" \
       -B "$work_dir/tmp:/var/tmp" \
       /blue/psb4353c/share/data/neurotools/qsiprep-26.3.0.sif /in /out/qsiprep participant \
       --participant-label "$subject" \
       --skip-bids-validation \
       --nprocs 10 \
       --omp-nthreads 5 \
       --mem 60000 \
       --output-spaces acpc:res-2mm MNI152NLin2009cAsym \
       --unringing-method mrdegibbs \
       --eddy-config /config/eddy_params.json \
       --gpu eddy \
       --stop-on-first-crash \
       -w /work -v -v

   date
   ```

   Update `base` if you have been using a different personal directory. `source_dir` must remain the instructor-provided dataset path. The container is QSIPrep 26.3.0, run the way the [QSIPrep installation documentation](https://qsiprep.readthedocs.io/en/stable/installation.html) describes for Apptainer. Scripts written for the older 1.1.1 container do not work with it: several options were renamed or removed.

<!-- INSTRUCTOR: changed for 26.3.0 on 2026-12-23. Removed: the FreeSurfer license bind and --fs-license-file (no longer an option). --output-resolution 2 became --output-spaces acpc:res-2mm MNI152NLin2009cAsym (the documented equivalent). Added: --gpu eddy (how 26.x asks for the GPU build of eddy). The QSIPrep documentation also shows --writable-tmpfs, but HiPerGator does not allow that option and the job stops if it is there; it is only needed to download extra templates, and the adult templates used here are inside the container. Checked: this exact option list is accepted by the 26.3.0 argument parser, and QSIPrep's planning tool (qsiplan 0.5.0) plans TOPUP + eddy for sub-CON03 and sub-CON04 with no errors. Real run: sub-CON03 finished with no errors on 2026-12-23 using --gpu none, 8 cores and 32 GB, in about 2 hours 10 minutes, so the options, data, memory (on CPU) and file names are confirmed. Not checked: the GPU version on this page (--nv and --gpu eddy). Run it once when you have GPU access, then set --time, --mem and --cpus-per-task from sacct. If GPUs are scarce, the job can run without one: remove the --partition and --gpus lines and --nv, change --gpu eddy to --gpu none, and set --time to 4 hours. The scans are 2.5 mm; acpc:res-2mm keeps your earlier 2 mm setting, and acpc:res-nativemin would keep 2.5 mm. -->

4. **Save the file as `sub-CON03_qsiprep.sh` in your own `code` directory.**

   Then, make a copy of that script in the same `code` directory and name it:

   ```bash
   sub-CON04_qsiprep.sh
   ```

5. **Edit the new `sub-CON04_qsiprep.sh` file so it runs the other participant.**
   Change `CON03` to `CON04` in these three places:

   - two in the `#SBATCH` section at the top
   - the `subject=sub-CON03` assignment (used for both the participant label and its work directory)

6. **Submit one subject, check it, then submit the other.** From within the `code` directory:

   ```bash
   sbatch sub-CON03_qsiprep.sh
   squeue -u "$USER"
   ```

   Each job asks for 10 cores, 64 GB of memory and a GPU, and the whole class shares the allocation, so **jobs will often wait in the queue (state `PD`) before they start**. A waiting job is not an error. Do not submit it again; a second copy only makes everyone's wait longer. Once running, a job has up to 3 hours to finish.

   When the first job has finished and its figure exists (see "What to turn in"), submit the second:

   ```bash
   sbatch sub-CON04_qsiprep.sh
   ```

   Before submitting anything, check `squeue -u "$USER"` and your existing logs. Submit each subject once; do not start another job for a subject that is running or already finished.

7. **Read the report.** QSIPrep writes a web page for each participant that summarizes everything it did. The Open OnDemand Files view cannot display it: clicking an `.html` file there shows the page's code as plain text. So download it and open it on your own computer:

   1. The report needs its pictures, which are in folders named `figures` inside `sub-CON03`. That folder also holds the processed images, which are large, so pack only the report and its pictures into one small file. In a HiPerGator terminal:

      ```bash
      cd /blue/psb4353c/share/students/$USER/Module10/derivatives/qsiprep
      zip -r -q sub-CON03_report.zip sub-CON03.html $(find sub-CON03 -type d -name figures)
      ls -lh sub-CON03_report.zip
      ```

   2. In Open OnDemand, choose **Files**, go to your `Module10/derivatives/qsiprep` folder, tick the box beside `sub-CON03_report.zip` and click **Download**.
   3. On your computer, unzip it. You get `sub-CON03.html` with a `sub-CON03` folder beside it. Open `sub-CON03.html` in your browser.

   If the pictures in the report are missing, the `sub-CON03` folder is not beside the `.html` file: unzip the whole file into one place and do not move the pieces apart. For the second participant, replace `CON03` with `CON04` everywhere in the three commands.

   Look for:

   - the **DWI Grouping** section at the top, which lists the scans QSIPrep found and says that the `acq-AP` and `acq-PA` scans were compared to measure the distortion. One warning there, `maxb-mismatch`, is expected: it only says that the short scan has no diffusion weighting;
   - the **before-and-after figures**. Each starts on one version; rest your mouse pointer on the picture and it switches back and forth, so you can see what changed. Look at **DWI Denoising**, **Gibbs Ringing Removal** and **B1 Bias Correction**. The last one is the figure you submit: it shows the bias-field correction, the step described above as evening out the "lighting". The change is subtle, so watch the labels in the corner (`Uncorrected` and `Bias corrected`). The top three rows are images with no diffusion weighting; the bottom three are strongly diffusion-weighted;
   - **Susceptibility distortion correction**, which shows the "un-squishing" done by TOPUP. Watch the front of the brain and the eyes. The figure below it draws the same correction as arrows, colored by how many millimeters the image was moved;
   - the **DWI Summary** plot. The line named `framewise_displacement` shows how much the head moved from one volume to the next, in millimeters, with the largest and average values printed at the right. In the colored grid below it, each column is a volume and each row is a slice; isolated bright squares are slices that Eddy found unusual;
   - the **Errors** section at the very bottom, which should say `No errors to report!`.

<!-- INSTRUCTOR: checked on 2026-12-24 against the real report from your CPU test of sub-CON03 (QSIPrep 26.3.0). This version's report has no color FA image, so that item was removed. In that run framewise displacement averaged 0.79 mm with a maximum of 1.54 mm. -->

## What to turn in

Submit two image files, one per participant. Each is the bias-correction figure from that participant's report:

```text
sub-CON03_ses-preop_res-2mm_desc-biascorrpost_dwi.svg
sub-CON04_ses-preop_res-2mm_desc-biascorrpost_dwi.svg
```

Each file is in that participant's `ses-preop/figures` folder. This command lists both with their full paths. Because of the `$USER` variable you can paste it as it is:

```bash
ls /blue/psb4353c/share/students/$USER/Module10/derivatives/qsiprep/sub-CON0[34]/ses-preop/figures/*biascorrpost_dwi.svg
```

If a participant's file is missing, that participant's job did not finish: see Troubleshooting below.

**Understanding check (part of this assignment).** Also complete the **Module 10 understanding check** in Canvas by the same due date. It has five multiple-choice questions on the main ideas of this page and two short answers about your own results, so do it after both participants have finished. Keep this page open while you answer, along with the two figures you are submitting and the QSIPrep report for each participant. The "Check your understanding" questions on this page are practice for it.

## Check your understanding

1. In the before-and-after figure you are submitting, what changed between the two versions, and which processing step does it show? In the distortion correction figure, where did the image change most, and why there?
2. From the `framewise_displacement` line in the DWI Summary plot, did either participant move much? How can you tell?
3. On a color FA image (see the background section at the top of this page), name one structure that is red, one that is green and one that is blue.

## Troubleshooting

### The job has been waiting a long time
Check its state with `squeue -u "$USER"`. `PD` means it is waiting for a GPU and memory to become free, which is normal when many classmates submit at once. Leave it. Contact the instructor only if it has been waiting for more than a day.


If your job started but the required `.svg` figures do not exist in your output directory, there was likely a processing error. Here are the most common culprits and how to fix them:

### Typos
Double-check your scripts for any typos in the file paths, participant IDs, or missing spaces.

### Incomplete Data
Check that you can read the shared `Module10/sub-CON03` and `Module10/sub-CON04` data and that your private `code/eddy_params.json` exists. Report missing shared files to the instructor; copying the dataset again will not fix a missing source file.

### The log says `unrecognized arguments`
You are running an older copy of the script, written for the previous QSIPrep container. Replace it with the script on this page.

### The log says `no CUDA device is visible`
QSIPrep was asked to use the GPU but could not see one. Check that the `#SBATCH --gpus=1` line and the `--nv` option are still in your script exactly as shown on this page.

### The log says `GroupingError`
QSIPrep stopped before processing because it could not work out how the scans go together. Check the `subject=` line for a typo, then send the log to the instructor.

### Out of Memory (OOM) Errors
Occasionally, the script can fail because the GPU ran out of memory during processing. You can check for this by opening the `.log` file created in your `code` directory.

Look for an error message like:

```text
parallel_for failed: cudaErrorMemoryAllocation: out of memory
```

#### How to fix it
Keep the log and the subject-specific work directory and ask the instructor about resuming the failed subject. Do not delete or rename the full dataset, make a new copy, or resubmit while that subject is still running. The other subject does not need to be reprocessed if it completed successfully.

#### If it keeps happening
Send the log and script to the instructor. A CUDA memory error concerns GPU memory; increasing the host RAM request (`--mem`) does not increase GPU memory. If the log instead reports a host-memory limit, the instructor can help adjust both the Slurm RAM request and QSIPrep's memory setting before resuming.

If processing still fails after troubleshooting, send me both of your scripts, and I will give you credit for the assignment.

## Optional videos

You do not need these; the background section at the top of this page covers the same ideas.

- Introduction to diffusion MRI: [https://youtu.be/l5XtngIbehg](https://youtu.be/l5XtngIbehg)
- Another introduction, for those interested: [https://youtu.be/1shFshj5Tgc](https://youtu.be/1shFshj5Tgc)

## After successful processing

Keep the QSIPrep derivatives, HTML reports and figures, scripts, configuration, and logs through grading. Once a subject has completed successfully, you have inspected its reports, and no job for that subject is running, its `Module10/work/sub-CON03` or `Module10/work/sub-CON04` folder is a candidate for instructor-guided cleanup. Removing it discards cached work needed for a quick resume. Do not delete the shared input data or your `derivatives/qsiprep` results. No automatic deletion is performed by the script.
