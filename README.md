# Adversarial Attacks on RF-based Drone Detection System

A standalone desktop evaluation dashboard and deep learning pipeline for Radio Frequency (RF) UAV signal processing, multi-level 2D-CNN classification, certified held-out testing, and white-box adversarial robustness evaluation.

The application processes dual-channel DroneRF spectra into `(33, 65, 1)` 2D log-STFT spectrograms, evaluates standalone and hierarchical transfer 2D-CNN classifiers strictly on certified held-out splits, benchmarks evasion resilience against **Stealth APGD** (with binary-search SNR refinement), **Targeted PGD**, **FGSM**, and **Random Noise (Control)** baselines, and exports stage-selective **PDF**, **Excel (`.xlsx`)**, and **Markdown (`.md`)** reports.

---

## Download — Windows Offline Installer (`v3.0.0`)

Download **`Drone_RF_v3.0.0_Setup.exe`** (`776.29 MB`) from **[Releases](https://github.com/07shb7/Adversarial-Attacks-on-RF-based-Drone-Detection-System/releases/latest)**.

| Property | Value |
| :--- | :--- |
| **Release** | `v3.0.0` |
| **Platform** | Windows 10 / 11 (64-bit, x64 CPU with AVX/AVX2) |
| **Disk Space** | ~5 GB free space |
| **Prerequisites** | **None** — Python 3.13, TensorFlow, CustomTkinter, OpenPyXL, Pytest, and Visual C++ Runtime are all bundled offline |
| **SHA-256** | `5DE6C585DA2BA09404EEDC6770884D7D9192DA96ED28C06068195615B304347B` |

---

## Quick Installation & Usage

1. **Run the Installer:** Double-click `Drone_RF_v3.0.0_Setup.exe` *(if Windows SmartScreen prompts because the installer is unsigned, click **More info → Run anyway**)*.
2. **Complete the Wizard:**
   - Default install directory: `%LOCALAPPDATA%\Drone RF Evaluation` (no Administrator rights required unless Microsoft Visual C++ Runtime needs installation).
   - Leave **External DroneRF Data Folder (Optional)** blank to use the bundled dataset immediately.
   - During installation, the setup automatically prepares and SHA-256-verifies the aligned 2-class, 4-class, and 10-class labeled datasets.
3. **Launch the Dashboard:** Open **RF Drone Detection Dashboard** from the Start Menu or Desktop.
   - **Step 4 (Model Testing)** and **Step 5 (Adversarial Attack)** open pre-selected to:
     - **Model:** `Project\Models\Main\model_transfer_Shared.keras`
     - **Dataset:** `Labeled Data\Labeled v1.0\RF_Data_Transfer.csv`
   - Choose **2-Class (Binary)**, **4-Class (Drone Family)**, or **10-Class (Type + Mode)** and click **Test Model** or **Run Attack**.
   - Export charts and metrics in **Step 6 (Results & Analytics)** as **PDF**, **Excel (`.xlsx`)**, or **Markdown (`.md`)**.
4. **Run the Automated Verification Suite:** Open **Run Verification Tests (48 Tests)** from the Start Menu to verify every component inside the isolated bundled runtime.

---

## Verified Held-Out Performance (`model_transfer_Shared.keras`)

Evaluated strictly on certified zero-overlap held-out splits (`n = 9,080`, `0` excluded overlap across all three source encoders):

| Task | Held-Out `n` | Accuracy | Weighted F1 | Drone Detection | False Alarm |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **2-Class (Binary)** | 9,080 | **100.00%** | 1.0000 | 100.00% | 0.00% |
| **4-Class (Drone Family)** | 9,080 | **95.73%** | 0.9573 | 100.00% | 0.00% |
| **10-Class (Type + Mode)** | 9,080 | **80.00%** | 0.7968 | 100.00% | 0.00% |

> **Threat Model Note:** Adversarial evaluations operate strictly in offline white-box **model-input feature space** (`attack_domain = model_input_feature_space`, `waveform_validation_status = not_evaluated`). Feature-array SNR is not physical over-the-air (OTA) RF SNR, and sample-level holdout does not establish independence between recordings.

---

## Optional External Datasets (Steps 1 & 2 Only)

`Drone_RF_v3.0.0_Setup.exe` alone is completely sufficient to run the dashboard, train models on labeled data (Step 3), run certified held-out testing (Step 4), run adversarial attacks & $\varepsilon$-sweeps (Step 5), export reports (Step 6), and execute the automated verification suite.

Only users wishing to re-run **Step 1 (RF Signal Aggregation)** from raw 10M-column recordings (`Dataset/`, ~41 GB) or **Step 2 (Dataset Labeling)** from windowed spectra (`Aggregated Data/`, ~815 MB) need to place those folders into the installation directory (accessible via Start Menu → **Open Project & Data Folder**) or point `DRONE_RF_DATA_DIR` to them.
