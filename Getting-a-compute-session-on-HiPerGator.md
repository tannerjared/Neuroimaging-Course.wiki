# Getting a compute session on HiPerGator

Every module tells you not to work on the "login node". This page explains what that means and the three ways to get somewhere you are allowed to work. Read it once before Module 3 and come back when a module says "start a session".

## Login node and compute nodes

When you first connect to HiPerGator you land on a **login node**: a small shared computer that everyone uses at the same time for looking at files and submitting work. Heavy processing there slows it down for everybody, and long or large processes may be stopped by the system.

The real work happens on **compute nodes**. You ask the scheduler (a program called **Slurm**) for some cores, some memory and some time; it finds a compute node with room and runs your work there.

You are on a login node if your prompt contains `login`, for example `[gatorlink@login5 ~]$`.

## Account and QOS

Every request names an **account** (who is paying) and a **QOS** (which pool of resources to draw from). For this class:

| Setting | Value | When to use it |
| --- | --- | --- |
| Account | `psb4353c` | Always |
| QOS | `psb4353c` | Short or small work. Uses the cores reserved for the class and usually starts quickly. |
| QOS | `psb4353c-b` | Longer or larger jobs ("burst"). Draws on spare cluster capacity so the class cores stay free. May take longer to start. |

Each module tells you which QOS to use. Ask for what the job needs, not more: a request for 8 cores and 24 hours that uses 2 cores for 1 hour makes everyone else in the class wait.

## Three ways to get a session

### 1. A terminal on a compute node (`srun`)

Use this for quick command-line work such as converting files.

1. Log in at [ood.rc.ufl.edu](https://ood.rc.ufl.edu).
2. Choose **Clusters**, then **HiperGator Shell Access** (that is how the menu spells it). A terminal opens in a new browser tab, on a login node.

   ![Screenshot of the top of the Open OnDemand page. The orange menu bar holds Apps, Files, Jobs, Clusters and Interactive Apps. The Clusters menu is open and shows one entry, HiperGator Shell Access.](images/gs-ood-clusters-menu.jpg)

   *The Clusters menu on the Open OnDemand dashboard.*

3. Paste this command and wait for the prompt to change from `login` to a node name such as `c0123`:

```bash
srun --account=psb4353c --qos=psb4353c --ntasks=1 --cpus-per-task=1 --mem=4gb --time=02:00:00 --pty bash -i
```

Change `--mem` and `--time` to what the module asks for. Type `exit` when you are finished so the cores are released.

A whole session, from start to finish, looks like this (the instructor's account, asking for 1 GB and 5 minutes):

![Screenshot of a HiPerGator terminal. On the login node the prompt reads jjtanner@login11 and hostname prints login11.ufhpc. After the srun command, two lines appear: srun: job 56794806 queued and waiting for resources, then srun: job 56794806 has been allocated resources. The prompt then reads jjtanner@c0700a-s1 and hostname prints c0700a-s1.ufhpc. After exit the prompt reads login11 again, and squeue lists only one other job, named ondemand.](images/gs-srun-session.jpg)

*What to notice: after the `srun` line nothing happens for a while except "queued and waiting for resources" (about a minute and a half here; it can be longer when the cluster is busy). Do not press Ctrl+C and do not run the command again. When "has been allocated resources" appears, the prompt changes from `login11` to the name of a compute node, here `c0700a-s1`, and `hostname` confirms it. After `exit` the prompt says `login11` again, and `squeue` no longer lists the session. (The `ondemand` job in the last lines is a separate HiPerGator Desktop session.)*

### 2. A batch job (`sbatch`)

Use this for anything that runs for a long time without you watching, such as FreeSurfer. You write a script whose first lines say what the job needs, then hand it to the scheduler.

```bash
sbatch my_script.sh        # submit; prints a job number
squeue -u $USER            # list your jobs: PD = waiting, R = running
scancel JOBID              # cancel a job (use the number sbatch printed)
```

When the job is no longer listed by `squeue`, it has finished or failed. To find out which, and how much time and memory it used:

```bash
sacct -j JOBID --format=JobID,JobName,State,Elapsed,MaxRSS,ReqMem
```

| State | Meaning | What to do |
| --- | --- | --- |
| `COMPLETED` | The script ran to the end | Still read the log: the program inside may have reported its own error |
| `FAILED` | A command in the script returned an error | Read the last lines of the log |
| `OUT_OF_MEMORY` | The job used more memory than it asked for | Raise `--mem`, with the instructor's guidance for long jobs |
| `TIMEOUT` | The job hit its time limit | Raise `--time`, or ask whether the job can be resumed |
| `PENDING` | Still waiting for resources | Wait. Do not submit it again. |

### 3. A graphical session through Open OnDemand

Use this when a module needs windows and menus: Freeview, FSLeyes, MATLAB, JupyterLab.

1. Log in at [ood.rc.ufl.edu](https://ood.rc.ufl.edu).
2. Open **Interactive Apps** and choose the app the module names. In the menu they are spelled **Hipergator Desktop**, **Matlab** and **Jupyter Notebook**.
3. Fill in the form with the cores, memory and hours the module gives. Enter `psb4353c` for the account and the QOS the module names.

   ![Screenshot of the Hipergator Desktop request form. At the left is the list of interactive apps with Hipergator Desktop selected. The form has boxes for Number of MPI Tasks, Number of CPU cores requested per MPI task, Maximum memory requested for this job in Gigabytes, SLURM Account, and QoS.](images/gs-ood-desktop-form.jpg)

   *The top of the Hipergator Desktop form. Leave "Number of MPI Tasks" at 1. The cores, memory, account and QOS boxes are the ones each module gives you values for; the time limit is farther down the form. (The 2 cores and 24 GB shown here are from the instructor's session, not values to copy.)*

4. Click **Launch**. You are taken to the **My Interactive Sessions** page, where the session appears as a card. The card shows the session's state while it waits for a compute node and starts up. When it says **Running**, click the blue **Launch Hipergator Desktop** button to connect. Before you click, you can drag **Image Quality** to the right for a sharper picture.

   ![Screenshot of the My Interactive Sessions page. A green card titled Hipergator Desktop shows 1 node, 2 cores, Running, the host name, the time remaining, sliders for Compression and Image Quality, a blue Launch Hipergator Desktop button, and a red Delete button.](images/gs-ood-session-card.jpg)

   *A running session. "Host" is the compute node you were given, and "Time Remaining" counts down to the limit you asked for.*

5. The desktop opens in your browser. In a Desktop session, open a terminal to type commands: click **Applications** at the top left, then **Terminal Emulator**.

   ![Screenshot of the HiPerGator Desktop with the Applications menu open at the top left. The entries are Run Program, Terminal Emulator, File Manager, Mail Reader, Web Browser, Settings, Administration, Accessories, Development, System and Log Out.](images/gs-desktop-applications-menu.png)

   *The Applications menu. Terminal Emulator is the one you need.*

   To paste a command from this wiki into that terminal, see "Copying and pasting into HiPerGator Desktop" in [Module 4](Module-4-MRI-QA-and-3D-Print-Prep).

When you are done, close the application and delete the session from the **My Interactive Sessions** page (the red **Delete** button on its card) so that the cores are released. Closing the browser tab does not end the session: it keeps running, and keeps using the class allocation, until its time runs out or you delete it.

## Loading software

Most programs must be loaded before use. Loading lasts only for the current terminal or job, so every new terminal and every batch script needs its own `module load` line.

```bash
module load freesurfer/7.4.1     # load a specific version
module load fsl                  # load the default version
module list                      # show what is loaded
```

If you see `command not found` for a program the module told you to use, the usual cause is a missing `module load`.

## Containers

Some course software comes as a **container**: one file (ending in `.sif`) that holds a program together with everything it needs. You run it with `apptainer`. A container cannot see your folders unless you connect them, which is what `-B` (or `--bind`) does:

```text
apptainer run -B /path/on/hipergator:/name/inside/container  container.sif  ...
```

The part before the colon is a real folder of yours. The part after the colon is the name the program inside the container will use for it. Modules 4, 8 and 10 give you the exact commands.

## Where your files go

Your work for this class lives in `/blue/psb4353c/share/students/$USER`. In a terminal, `$USER` is replaced by your Gatorlink ID automatically. In a window where you browse or type a path (MATLAB, CONN, file pickers), type your actual Gatorlink ID. See [Managing course storage](Managing-course-storage).

### Looking at your files in the browser

The **Files** menu on the Open OnDemand dashboard shows your folders as a web page. Use it to look at what a job produced, to download a result to your own computer, or to upload a script. Click a folder name to open it. To go straight to a folder, click **Change directory** and type its path.

![Screenshot of the Open OnDemand Files page showing a folder named fsqc_out. Buttons across the top read Open in Terminal, Refresh, New File, New Directory, Upload, Download, Copy/Move and Delete. Below them the path of the current folder is shown with a Change directory button. The table lists six folders and three files with their sizes and the time each was last changed.](images/m4-ood-files-fsqc.jpg)

*The Files page, here showing the results of the FSQC step in Module 4.*

Three things to know:

- **Pictures open; web pages do not.** Clicking a `.png` or `.jpg` shows the picture. Clicking an `.html` report shows its code as plain text, not the report. To read an HTML report, download it together with the folders beside it (tick their boxes, click **Download**) and open it on your own computer. Modules 4 and 10 say which files.
- **Download** gives you a single file as it is, and a folder as one `.zip` file.
- **Delete** here is permanent. There is no trash folder.
