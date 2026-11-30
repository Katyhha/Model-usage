# Model-usage
Model usage
**How to read this guide:** each step has two parts:

- **ICM**: how it was done at ICM, with the real paths.
- **Outside ICM**: what someone with their own GPU cluster or GPU workstation should do instead.

**Placeholders used in the "Outside ICM" parts:**

| Placeholder | Replace with |
|---|---|
| `<username>` | your username on the cluster |
| `<login-node>` | address of your cluster's login node |
| `<scans_folder>` | folder containing your original scans |
| `<results_folder>` | where you want to keep the segmentations |

The project path is written as `~/mrgfus-nnunet-predict`. If your project is somewhere else, change the path.

**Output labels:**

| Value | Label |
|---|---|
| 0 | background |
| 1 | zone_1_necrotic_core |
| 2 | zone_2_cytotoxic_edema |
| 3 | zone_3_vasogenic_edema |

**Overview:**

```
  input_raw/    original scans
      │  strip.sh  (skull stripping)
  input_brain/
      │  prepare_prediction_inputs.py
  input/        CASEID_0000.nii.gz   ──► predict.sh / jobs/predict.bash (GPU)
  output/       CASEID.nii.gz        ◄── segmentations with labels 0/1/2/3
```

---

## Step 0. Python environment

### ICM
Nothing to do. PyTorch and nnU-Net are already installed in the shared environment `voxtell`, and the nnU-Net source code for `t2_3d` is already set up.

### Outside ICM
This step is **required**. Do it on the machine where the prediction will run: the cluster or the GPU workstation.

```bash
conda create -n nnunet python=3.10 -y
conda activate nnunet
```

Install PyTorch **first**, matching your GPU and CUDA version. Get the exact command from https://pytorch.org (Get Started). For example:
```bash
pip install torch --index-url https://download.pytorch.org/whl/cu121   # example for CUDA 12.1
```

Then install nnU-Net (**this exact version**, the one the models were tested with) and nibabel:
```bash
pip install nnunetv2==2.8.1 nibabel
```

Check the installation:
```bash
python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
```
- `True` means the GPU is visible.
- Login nodes usually have no GPU, so `False` is normal there. To check on a GPU node, open one with `srun --gres=gpu:1 --pty bash` and run the command again.
- On a Mac (Apple Silicon), use this check instead: `python -c "import torch; print(torch.backends.mps.is_available())"`

**For `t2_3d` only:** you also need nnU-Net from source. The pip version cannot load this model.
```bash
cd ~
git clone https://github.com/MIC-DKFZ/nnUNet.git
cd nnUNet
git checkout bbf1222f
ls nnunetv2/training/nnUNetTrainer/pretraining/    # must contain pretrainedTrainer.py
pwd                                                # you will need this path for NNUNET_SRC_DIR (Step 4)
```

---

## Step 1. Download the model

You only need the zip for the model you will use:

| Model | File |
|---|---|
| `t2_ax` (axial T2) | `T2AXLesion_ResEncL_3d_fullres_R3.zip` |
| `t2_3d` (3D isotropic T2) | `T23DLesion_nnSSL_ResEncL_3d_fullres.zip` |

Verify the download:
```bash
md5sum T2AXLesion_ResEncL_3d_fullres_R3.zip     # Linux
md5 T2AXLesion_ResEncL_3d_fullres_R3.zip        # macOS
```
If the checksum does not match, the download was interrupted. Download the file again.


---

## Step 2. Download the code

**Option b: ZIP from the browser** (Code → Download ZIP):
```bash
cd ~/Downloads
file mrgfus-nnunet-predict-main.zip          # must say "Zip archive data", not "HTML document"
unzip mrgfus-nnunet-predict-main.zip
mv mrgfus-nnunet-predict-main mrgfus-nnunet-predict   # GitHub adds "-main"; remove it
```

Running `git clone` directly on the cluster is the easiest option. Step 3 is then not needed.

---

## Step 3. Copy the code and model to where the prediction runs

### ICM
```bash
cp -r /home/ekaterina.ivanova/Downloads/mrgfus-nnunet-predict /network/iss/home/ekaterina.ivanova/
cp /home/ekaterina.ivanova/Downloads/T2AXLesion_ResEncL_3d_fullres_R3.zip   /network/iss/home/ekaterina.ivanova/
cp /home/ekaterina.ivanova/Downloads/T23DLesion_nnSSL_ResEncL_3d_fullres.zip /network/iss/home/ekaterina.ivanova/
```

Why this is needed: `/network/iss/home/...` is mounted on both the workstation and the cluster. The cluster cannot see the workstation's `~/Downloads`, so the files are copied to the shared folder. The third line is only needed if you will run `t2_3d`.

### Outside ICM
What to do depends on where you downloaded everything:

| Situation | What to do |
|---|---|
| Everything was downloaded directly on the cluster or GPU workstation | **skip this step** |
| Your computer and cluster share a network folder (like at ICM) | plain `cp` into that folder |
| No shared folder | copy over the network with `rsync` or `scp` (commands below) |

Copying over the network:
```bash
rsync -av ~/Downloads/mrgfus-nnunet-predict <username>@<login-node>:~/
scp ~/Downloads/T2AXLesion_ResEncL_3d_fullres_R3.zip <username>@<login-node>:~/
```

If there is no shared folder, it is simpler to do **all remaining steps on the cluster**.

---

## Step 4. Edit `env.sh`

### ICM
```bash
cd /network/iss/home/ekaterina.ivanova/mrgfus-nnunet-predict
nano env.sh
```

In the block marked `>>> EDIT THIS SECTION <<<`:
```bash
export MODEL="t2_ax"        # t2_ax or t2_3d
export DEVICE="cuda"
export CONDA_ENV="voxtell"  # voxtell is required for t2_3d; t2_ax also works with ptorch23
```

Save with Ctrl+O, then Enter. Exit with Ctrl+X. Then check the first line:
```bash
head -n 1 env.sh            # must be exactly #!/bin/bash
```

### Outside ICM
Edit the same block, with your own values:
```bash
export MODEL="t2_ax"        # or t2_3d
export DEVICE="cuda"        # "mps" on Apple Silicon, "cpu" without a GPU (very slow)
export CONDA_ENV="nnunet"   # the environment name from Step 0
```

**Important:** the other settings default to the ICM cluster. Find them and change them:
```bash
cd ~/mrgfus-nnunet-predict
grep -n -E "CONDA_SH|FREESURFER_HOME|partition|PARTITION|NNUNET_SRC_DIR" env.sh jobs/*.bash
```
### For me
```bash
cd /network/iss/home/ekaterina.ivanova/mrgfus-nnunet-predict
ls env.sh
sed -i.bak \
  -e 's/^export MODEL=.*/export MODEL="t2_ax"/' \
  -e 's/^export DEVICE=.*/export DEVICE="cuda"/' \
  -e 's/^export CONDA_ENV=.*/export CONDA_ENV="voxtell"/' env.sh
```

| Setting | What to set |
|---|---|
| `CONDA_SH` | path to your `conda.sh` (see below how to find it), or leave empty if your environment is already active |
| `FREESURFER_HOME` | your FreeSurfer installation; leave as is if you skull-strip another way (Step 7) |
| SLURM partitions (in `env.sh` and `jobs/*.bash`) | your cluster's partitions; `sinfo` lists them |
| `NNUNET_SRC_DIR` | `t2_3d` only: full path to the `nnUNet` folder from Step 0 |

To find the path to `conda.sh`:
```bash
echo "$(conda info --base)/etc/profile.d/conda.sh"
```

---

## Step 5. Load the settings and install the model

### ICM
```bash
cd /network/iss/home/ekaterina.ivanova/mrgfus-nnunet-predict
source env.sh
nnUNetv2_install_pretrained_model_from_zip /network/iss/home/ekaterina.ivanova/T2AXLesion_ResEncL_3d_fullres_R3.zip
source env.sh
ls "$MODEL_DIR"         # dataset.json  dataset_fingerprint.json  fold_0 ... fold_4  plans.json
```

- `source env.sh` activates the environment and sets the paths. Run it in **every new terminal**.
- Installing the model unpacks it into `nnUNet_results/`. You only do this once.
- The warnings `nnUNet_raw / nnUNet_preprocessed is not defined` are normal. Those folders are only used for training.

### Outside ICM
Use the same commands, with the **full path** to your zip:
```bash
cd ~/mrgfus-nnunet-predict
source env.sh
nnUNetv2_install_pretrained_model_from_zip /full/path/to/T2AXLesion_ResEncL_3d_fullres_R3.zip
source env.sh
ls "$MODEL_DIR"
```

- A full path is safer than `~`, because `~` can point to different folders on your computer and on the cluster.
- The zip must match the `MODEL` set in `env.sh`.
- `nnUNetv2_install_pretrained_model_from_zip: command not found` means the environment is not active. Check `CONDA_ENV` and `CONDA_SH` in `env.sh`.
- After a successful install, you can delete the zip.

---

## Step 6. Put the scans in `input_raw/`

### ICM
for the meeting with 1 patient:
```bash
cd /network/iss/home/ekaterina.ivanova/mrgfus-nnunet-predict
rm -f input_raw/* input_brain/* input/*      # clear previous runs
cp /network/iss/cenir/analyse/irm/studies/INSIGHTEC/DIFF_long/CEM43/AllT2/ALFi_T2ax.nii.gz input_raw/
ls input_raw | wc -l          # 
```
```bash
cd /network/iss/home/ekaterina.ivanova/mrgfus-nnunet-predict
cp /network/iss/cenir/analyse/irm/studies/INSIGHTEC/DIFF_long/CEM43/AllT2/*_T2ax.nii.gz input_raw/
ls input_raw | wc -l          # 105
```

### Outside ICM
```bash
cd ~/mrgfus-nnunet-predict
cp <scans_folder>/*.nii.gz input_raw/
ls input_raw | wc -l
```

File requirements:
- Files must be `.nii` or `.nii.gz`. Any filename is accepted.
- **The case ID is the text before the first underscore.** For example, `P01_T2ax.nii.gz` → `P01`.
- Do not use underscores inside the ID itself. `patient_01_t2.nii.gz` becomes `patient`, so different patients can collide.
- Use the right scan type: axial T2 for `t2_ax`, 3D isotropic T2 for `t2_3d`.

If your scans are DICOM, convert them to NIfTI first, for example with `dcm2niix`:
```bash
dcm2niix -z y -f P01_T2ax -o input_raw/ <patient_dicom_folder>
```

---

## Step 7. Skull stripping

### ICM
(I run this on the workstation, because the CPU queue on the cluster was pending for hours):
With one scan this takes about 1 minute, so we can do it during the meeting.
```bash
cd /network/iss/home/ekaterina.ivanova/mrgfus-nnunet-predict
source env.sh
nohup bash strip.sh > logs/strip_all.log 2>&1 &
tail -f logs/strip_all.log    # Ctrl+C only stops watching, not the job
```

- `strip.sh` uses SynthStrip (FreeSurfer). Results go to `input_brain/`, and the originals are backed up in `backups_originals/`.
- `nohup ... &` keeps the job running in the background, even if you close the terminal.
- It is done when the end of the log shows `SUMMARY` with `Failed: 0`.
- At ICM it took about 1 minute per axial scan.
- nibabel had to be installed once: `python -m pip install --user nibabel`

### Outside ICM
This step is **required**. On scans that still include the skull, the model produces wrong results. Choose one option.

#### Which option?

It depends on where `mri_synthstrip` is available:

```
Is FreeSurfer 7.3+ installed on your own computer?
  ├─ yes → option a
  └─ no  → Is FreeSurfer available on your cluster?
             ├─ yes → option b
             └─ no  → option c (SynthStrip in a container)
```

Check on your computer:

```bash
which mri_synthstrip
```

If a path is printed (for example `/usr/local/freesurfer/7.4.1/bin/mri_synthstrip`), use **option a**. If nothing is printed, FreeSurfer is missing or not loaded.

Check on the cluster (after `ssh` to the login node):

```bash
module avail freesurfer
```

If FreeSurfer 7.3 or newer is listed, use **option b**. Otherwise use **option c**, or ask your cluster administrators.

<details>
<summary><b>Option a: FreeSurfer on your own computer</b></summary>

<br>

Use this if you work on your own machine with FreeSurfer, for example the GPU workstation that will also run the prediction.

**1. Find where FreeSurfer is installed:**

```bash
echo $FREESURFER_HOME
```

If this prints nothing, take the output of `which mri_synthstrip` and remove `/bin/mri_synthstrip` from the end, for example `/usr/local/freesurfer/7.4.1`.

**2. Put this path in `env.sh`.** By default it points to the ICM cluster. Find the line:

```bash
grep -n FREESURFER_HOME env.sh
```

Replace the value (Linux):

```bash
sed -i 's|^export FREESURFER_HOME=.*|export FREESURFER_HOME="/usr/local/freesurfer/7.4.1"|' env.sh
```

On macOS, write `sed -i ''` instead of `sed -i`.

**3. Start skull stripping:**

```bash
cd ~/mrgfus-nnunet-predict
source env.sh
which mri_synthstrip                          # must be found
nohup bash strip.sh > logs/strip.log 2>&1 &
```

- `nohup ... &` runs the job in the background. It keeps running even if you close the terminal.
- `> logs/strip.log 2>&1` writes everything the script prints into `logs/strip.log`.

**4. Watch the progress:**

```bash
tail -f logs/strip.log        # Ctrl+C only stops watching, the job continues
```

It is done when the end of the log shows `SUMMARY` with `Failed: 0`. Rough timing: about 1 minute per axial scan; 3D scans take much longer (about 2–3 hours for 85 scans).

If you get an error about `nibabel`, install it once:

```bash
python -m pip install --user nibabel
```

</details>

<details>
<summary><b>Option b: FreeSurfer on your cluster</b></summary>

<br>

On a cluster, heavy computation must not run on the login node (the machine you reach with `ssh`). It is submitted to the queue as a job instead. `jobs/strip.bash` does this: it sends `strip.sh` to a CPU node.

**1. Find the FreeSurfer path on the cluster:**

```bash
module load freesurfer        # use the exact module name from "module avail"
echo $FREESURFER_HOME
```

Put this path in `env.sh` as in option a, step 2.

**2. Set the CPU partition of your cluster.** `jobs/strip.bash` uses ICM partition names, which do not exist on other clusters. List your partitions:

```bash
sinfo
```

Find where the partition is set:

```bash
grep -n -i partition env.sh jobs/strip.bash
```

Replace the ICM partition name with a CPU partition of your cluster (for example `cpu` or `normal`).

**3. Submit the job:**

```bash
cd ~/mrgfus-nnunet-predict
source env.sh
bash jobs/strip.bash          # prints the job number
```

**4. Monitor it:**

```bash
squeue -u $USER               # PD = waiting, R = running, not listed = finished
ls logs/                      # find the log file of this job
tail -f logs/<log_file>
```

It is done when the log shows `SUMMARY` with `Failed: 0`.


</details>

<details>
<summary><b>Option c: no FreeSurfer (SynthStrip container)</b></summary>

<br>

You do not need the whole FreeSurfer for one program. SynthStrip is also available as a **container**: a ready-made package that runs without installation.

- On your own computer, use **Docker** ([Docker Desktop](https://www.docker.com)).
- Clusters usually do not allow Docker; they have **Apptainer** (formerly Singularity) instead. Check with `which apptainer singularity`.

The idea: strip the skull with the container first, then give the stripped scans to `strip.sh`. It detects that the skull is already removed and simply copies them to `input_brain/`.

**c1. Docker (your own computer)**

```bash
cd ~/mrgfus-nnunet-predict
mkdir -p stripped
for f in <scans_folder>/*.nii.gz; do
  docker run --rm -v "$(dirname "$f")":/in -v "$PWD/stripped":/out freesurfer/synthstrip \
    -i /in/$(basename "$f") -o /out/$(basename "$f")
done
```

| part | what it does |
|---|---|
| `mkdir -p stripped` | creates a folder for the results |
| `for f in <scans_folder>/*.nii.gz; do ... done` | repeats the command for every scan; replace `<scans_folder>` with your folder |
| `docker run --rm` | runs the container and removes it afterwards |
| `-v folder:/in`, `-v ...:/out` | makes your folders visible inside the container |
| `freesurfer/synthstrip` | the container; downloaded automatically the first time |
| `-i`, `-o` | input and output scan; the file name stays the same |

On a Mac with an Apple chip (M1/M2/M3), you may need to add `--platform linux/amd64` right after `docker run --rm`. It will run slower.

**c2. Apptainer (cluster)**

Download the container once:

```bash
cd ~/mrgfus-nnunet-predict
apptainer pull synthstrip.sif docker://freesurfer/synthstrip
```

Process the scans on a compute node, not on the login node:

```bash
srun --cpus-per-task=4 --mem=16G --time=04:00:00 --pty bash
cd ~/mrgfus-nnunet-predict
mkdir -p stripped
for f in <scans_folder>/*.nii.gz; do
  apptainer run synthstrip.sif -i "$f" -o stripped/$(basename "$f")
done
```

If Apptainer cannot see your scans folder, add it explicitly: `apptainer run --bind <scans_folder> synthstrip.sif ...`

**After c1 or c2**

```bash
ls stripped | wc -l           # same number as your original scans
cp stripped/*.nii.gz input_raw/
source env.sh
bash strip.sh                 # now it only checks the scans and copies them to input_brain/
```

This is fast (checking and copying only), so it can run without the queue.

If `strip.sh` still reports `mri_synthstrip not found`, copy the scans by hand:

```bash
cp stripped/*.nii.gz input_brain/
```

The next step (`prepare_prediction_inputs.py`) checks again that the skull is removed.

</details>

#### Check the result

1. The number of files matches:

   ```bash
   ls input_raw | wc -l
   ls input_brain | wc -l
   ```

2. No errors in the log (options a and b): `SUMMARY` with `Failed: 0`.

3. Look at at least one scan. Only the brain should be visible, without skull or skin, and the brain should not be cut off:

   ```bash
   itksnap -g input_brain/<one_scan>.nii.gz &
   ```

> [!WARNING]
> Do not run `strip.sh` directly on a cluster login node. Many clusters do not allow heavy computation there.

If your scans are DICOM, convert them to NIfTI first, for example with [`dcm2niix`](https://github.com/rordenlab/dcm2niix):

```bash
dcm2niix -z y -f P01_T2ax -o input_raw/ <patient_dicom_folder>
```

## Step 8. Rename the files for nnU-Net

### ICM
```bash
python scripts/prepare_prediction_inputs.py --in-dir "$BRAIN_DIR" --out-dir "$INPUT_DIR"
ls input                      # ALFi_0000.nii.gz
```

### Outside ICM
This step is the same. Run it from the project folder, after `source env.sh`. Otherwise `$BRAIN_DIR` and `$INPUT_DIR` are empty.
```bash
cd ~/mrgfus-nnunet-predict
source env.sh
python scripts/prepare_prediction_inputs.py --in-dir "$BRAIN_DIR" --out-dir "$INPUT_DIR"
ls input | wc -l              # same number as your scans
```

If the script stops with an error, the usual causes are:
- two files map to the same case ID (see the underscore rule in Step 6);
- a scan is not skull-stripped (go back to Step 7).

---

## Step 9. Prediction

### ICM
```bash
ssh sphpc-login02
cd /network/iss/home/ekaterina.ivanova/mrgfus-nnunet-predict
source env.sh                 # check that it says model = t2_ax
bash jobs/predict.bash        # submits a GPU job and prints its number
squeue -u $USER               # PD = waiting, R = running, not listed = finished
tail -f logs/predict-<job_number>.out
```

To cancel a job: `scancel <job_number>`

### Outside ICM
Choose one of three options.

**Option 1: GPU workstation (no queue).**
```bash
cd ~/mrgfus-nnunet-predict
source env.sh
bash predict.sh
```

**Option 2: your own SLURM cluster.** Either fix the partitions in `jobs/predict.bash` (Step 4) and run `bash jobs/predict.bash`, or write your own file `my_predict.sbatch`:
```bash
#!/bin/bash
#SBATCH --job-name=mrgfus_pred
#SBATCH --partition=<gpu_partition>   # list partitions with: sinfo
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=06:00:00
#SBATCH --output=logs/predict-%j.out
cd ~/mrgfus-nnunet-predict
source env.sh
bash predict.sh
```

Submit and monitor:
```bash
sbatch my_predict.sbatch
squeue -u $USER
tail -f logs/predict-<job_number>.out
```

**Option 3: another scheduler (PBS, LSF, etc.).** Inside the job you need the same three lines:
```bash
cd ~/mrgfus-nnunet-predict
source env.sh
bash predict.sh
```

**If `predict.sh` does not work (`t2_ax` only)**, you can call nnU-Net directly:
```bash
export nnUNet_results=~/mrgfus-nnunet-predict/nnUNet_results
nnUNetv2_predict -i input -o output -d Dataset727_T2AXLesion_R3 -c 3d_fullres \
    -p nnUNetResEncUNetLPlans -tr nnUNetTrainer -f 0 1 2 3 4
```

If you get `CUDA out of memory`, close other programs using the GPU, or request a node with more GPU memory.

---

## Step 10. Check and save the results

### ICM

for demo:
```bash
cd /network/iss/home/ekaterina.ivanova/mrgfus-nnunet-predict
ls output/*.nii.gz | wc -l                     # 1
python -c "import nibabel as nib; print(nib.load('output/ALFi.nii.gz').shape)"   # (448,448,50)
mkdir -p demo_results && mv output demo_results/output_t2ax
```

```bash
cd /network/iss/home/ekaterina.ivanova/mrgfus-nnunet-predict
ls output/*.nii.gz | wc -l                                       # 105
python -c "import nibabel as nib; print(nib.load('output/ALFi.nii.gz').shape)"   # (448,448,50)
mkdir -p results_t2ax && mv output results_t2ax/output
cp results_t2ax/output/*.nii.gz /network/iss/cenir/analyse/irm/studies/INSIGHTEC/DIFF_long/CEM43/nnunet_t2ax_seg/
```

### Outside ICM
This step is the same, with your own case IDs and results folder:
```bash
cd ~/mrgfus-nnunet-predict
ls output/*.nii.gz | wc -l                       # same number as files in input/
python -c "import nibabel as nib; print(nib.load('output/P01.nii.gz').shape)"
mkdir -p results_t2ax && mv output results_t2ax/output
mkdir -p <results_folder>
cp results_t2ax/output/*.nii.gz <results_folder>/
```

The shape `(448,448,50)` is specific to the ICM data. Your segmentation should have **the same shape as your input scan**. Check with:
```bash
python -c "import nibabel as nib; print(nib.load('input/P01_0000.nii.gz').shape)"
```

Move the results right away: `output/` is overwritten by the next run.

nnU-Net also writes `dataset.json`, `plans.json` and `predict_from_raw_data_args.json` into `output/`. They record the settings used and can be ignored.

If the prediction ran on a cluster without a shared folder, copy the results back to your computer:
```bash
rsync -av <username>@<login-node>:~/mrgfus-nnunet-predict/results_t2ax/ ./results_t2ax/
```

---

## Step 11. Viewing in ITK-SNAP

### ICM

for demo:
```bash
P=/network/iss/home/ekaterina.ivanova/mrgfus-nnunet-predict
S=/network/iss/cenir/analyse/irm/studies/INSIGHTEC/DIFF_long/CEM43
~/Downloads/itksnap-*/bin/itksnap -g $S/AllT2/ALFi_T2ax.nii.gz -s $P/demo_results/output_t2ax/ALFi.nii.gz -l $P/zones_labels.txt &
```

```bash
P=/network/iss/home/ekaterina.ivanova/mrgfus-nnunet-predict
S=/network/iss/cenir/analyse/irm/studies/INSIGHTEC/DIFF_long/CEM43
~/Downloads/itksnap-*/bin/itksnap -g $S/AllT2/ALFi_T2ax.nii.gz -s $S/nnunet_t2ax_seg/ALFi.nii.gz -l $P/zones_labels.txt &
```

- `-g` is the scan, `-s` is the segmentation, `-l` sets the zone names and colors.
- Colors: red = necrotic core, green = cytotoxic edema, blue = vasogenic edema.

### Outside ICM
Install ITK-SNAP from https://www.itksnap.org. On your own computer, the command is the same:
```bash
itksnap -g <scans_folder>/P01_T2ax.nii.gz -s <results_folder>/P01.nii.gz -l ~/mrgfus-nnunet-predict/zones_labels.txt &
```

- `zones_labels.txt` is in the repository. If the code is only on the cluster, copy this file to your computer.
- FSLeyes and 3D Slicer also work, because the segmentation is in the same space as the scan.
- You can open either the **original** scan (with skull) or the one from `input_brain/`. Both are aligned with the segmentation.

---

## Step 12. The same for the 3D model (`t2_3d`)

### ICM
```bash
nano env.sh                    # MODEL="t2_3d", CONDA_ENV="voxtell"
source env.sh
nnUNetv2_install_pretrained_model_from_zip /network/iss/home/ekaterina.ivanova/T23DLesion_nnSSL_ResEncL_3d_fullres.zip
rm -f input_raw/* input_brain/* input/*
cp /network/iss/cenir/analyse/irm/studies/INSIGHTEC/DIFF_long/CEM43/AllT2_3D/*_T23D.nii.gz input_raw/   # 85
nohup bash strip.sh > logs/strip_3d.log 2>&1 &      # ~2–3 hours
python scripts/prepare_prediction_inputs.py --in-dir "$BRAIN_DIR" --out-dir "$INPUT_DIR"
```

Then repeat Steps 9–10. The output shape is `(176,256,256)`. Save the results to `results_t2_3d/` and `nnunet_t2_3d_seg/`.

### Outside ICM
1. Do the "For `t2_3d` only" part of Step 0: clone nnU-Net and run `git checkout bbf1222f`.
2. In `env.sh`, set:
   ```bash
   export MODEL="t2_3d"
   export CONDA_ENV="nnunet"
   ```
   and set `NNUNET_SRC_DIR` to the full path of the `nnUNet` folder.
3. Then follow the same steps as ICM, with your own paths:
   ```bash
   source env.sh
   nnUNetv2_install_pretrained_model_from_zip /full/path/to/T23DLesion_nnSSL_ResEncL_3d_fullres.zip
   rm -f input_raw/* input_brain/* input/*
   cp <3D_scans_folder>/*.nii.gz input_raw/
   nohup bash strip.sh > logs/strip_3d.log 2>&1 &
   python scripts/prepare_prediction_inputs.py --in-dir "$BRAIN_DIR" --out-dir "$INPUT_DIR"
   ```
4. Then do Steps 9–10. Save the results to `results_t2_3d/`, so they don't get mixed up with the `t2_ax` results.

Notes:
- For `t2_3d`, do not use the direct `nnUNetv2_predict` command from Step 9. This model uses a different trainer (`PretrainedTrainer`). Use `predict.sh`.
- The error `the nnssl extension is not importable` means `NNUNET_SRC_DIR` is missing or wrong.

**For everyone:** only change `MODEL` in `env.sh` when you have no jobs waiting in the queue. A job that has not started yet may read the new settings.

---

## Common errors (same for everyone)

| Message / symptom | What to do |
|---|---|
| `command not found` (nnUNetv2_…) | `source env.sh`; check `CONDA_ENV` and `CONDA_SH` |
| strange errors right at `source env.sh` | the first line must be exactly `#!/bin/bash` (`head -n 1 env.sh`) |
| `trained model not found` | Step 5; the zip must match `MODEL` |
| `no scans found in input/` | Step 8; files must end in `_0000.nii.gz` |
| `N image(s) are not skull-stripped` | Step 7 |
| `mri_synthstrip not found` | set `FREESURFER_HOME`, or use Step 7 option c |
| `the nnssl extension is not importable` | set `NNUNET_SRC_DIR` (`t2_3d` only) |
| `sbatch not found` | you are not on a cluster: use `bash predict.sh` |
| empty variables, "file not found" | commands were not run from the project folder |
| `CUDA out of memory` | free the GPU, request a bigger GPU, or set `DEVICE="cpu"` (slow) |
| warning that `nnUNet_raw` / `nnUNet_preprocessed` are not set | harmless, only used for training |

---
