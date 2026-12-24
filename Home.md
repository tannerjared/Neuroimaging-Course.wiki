Welcome to Neuroimaging Applications and Analyses with Lab, a course taught by Dr. Jared Tanner at the University of Florida. Below are the tutorials and instructions for the course modules.

These work with data provided in the course and are specific to our high performance cluster system (HiPerGator), but can be adapted for other systems and data.

## Read these two pages first

- [Getting a compute session on HiPerGator](Getting-a-compute-session-on-HiPerGator): what a login node is, and the three ways to get somewhere you are allowed to run things.
- [Managing course storage](Managing-course-storage): where your files go. Set up each module once and reuse existing results.

All of your work goes in `/blue/psb4353c/share/students/$USER`. In a terminal, `$USER` is replaced by your Gatorlink ID automatically.

## The written pages are complete

Every module page contains everything you need to finish that module: the background, each step, what you should see, and what to do when something goes wrong. **You never need to watch a video.** Some pages end with a short list of optional videos recorded in earlier years. They can be helpful if you like to see someone click through a program, but their paths, software versions and data are often out of date. Where a video and a page disagree, the page is right.

## Modules

| Week | Module | What you do |
| --- | --- | --- |
| 1 | Module 1 (in Canvas only) | Write a summary of one neuroimaging modality |
| 2 | [Module 2: Bash Basics for MRI Neuroimaging](Module-2:-Bash-Basics-for-MRI-Neuroimaging) | Learn the command line and submit your first HiPerGator job |
| 2 | [Alternative Module 2: Bash on HiPerGator with JupyterLab](Alternative-Module-2:-Introduction-to-Bash-on-HiPerGator-With-JupyterLab) | The same skills with the tutorial and terminal side by side in JupyterLab |
| 3 | [Module 3: FreeSurfer on HiPerGator](Module-3-FreeSurfer-on-HiPerGator) | Convert DICOMs, organize two scans in BIDS format, and run FreeSurfer |
| 4 | [Module 4: MRI QA and 3D Print Prep](Module-4-MRI-QA-and-3D-Print-Prep) | Check image and FreeSurfer quality with FSQC and CAT12; export a brain for 3D printing |
| 5 | [Module 5: FreeSurfer GLM](Module-5-FreeSurfer-GLM) | Export FreeSurfer measurements and run a group analysis on the cortical surface |
| 6–7 | [Module 6: FSL ANAT](Module-6-FSL-ANAT) | Run the FSL structural tools on one scan with `fsl_anat` |
| 8 | [Module 7: CAT12 VBM](Module-7-CAT12-VBM) | Compare gray matter volume between two groups, voxel by voxel |
| 9 | [Module 8: Brain Age](Module-8-Brain-Age) | Predict age from a brain scan with a trained model |
| 10–12 | [Module 9: Resting-State fMRI with CONN](Module-9-Resting-State-fMRI-with-CONN) | Preprocess resting-state fMRI and analyze functional connectivity |
| 13 | [Module 10: Diffusion Imaging](Module-10-Diffusion-Imaging) | Preprocess diffusion MRI with QSIPrep |

## In-class activities

- [Age vs Thickness GLM Simulation](Age-vs-Thickness-GLM-Simulation) (week 5): a regression in a spreadsheet, linked to Module 5.
- [Registration Example Using Jupyter](Registration-Example-Using-Jupyter) (week 6): rigid, affine and non-linear registration, linked to Module 6.

## For the instructor

- [Instructor setup and storage planning](Instructor-setup-and-storage-planning)
