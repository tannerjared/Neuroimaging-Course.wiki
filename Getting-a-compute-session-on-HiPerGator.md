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
2. Choose **Clusters**, then **HiPerGator Shell Access**. A terminal opens on a login node.
3. Paste this command and wait for the prompt to change from `login` to a node name such as `c0123`:

```bash
srun --account=psb4353c --qos=psb4353c --ntasks=1 --cpus-per-task=1 --mem=4gb --time=02:00:00 --pty bash -i
```

Change `--mem` and `--time` to what the module asks for. Type `exit` when you are finished so the cores are released.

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
2. Open **Interactive Apps** and choose the app the module names: **HiPerGator Desktop**, **MATLAB** or **JupyterLab**.
3. Fill in the form with the cores, memory and hours the module gives. Enter `psb4353c` for the account and the QOS the module names.
4. Click **Launch**, wait for the session to be ready, then click the button to connect.
5. In a Desktop session, open a terminal from the Applications menu to type commands.

When you are done, close the application and delete the session from the **My Interactive Sessions** page so that the cores are released.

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
