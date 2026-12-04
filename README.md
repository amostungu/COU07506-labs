# COU07506 – Digital Signal Processing (DSP) Labs

A collection of Python laboratory exercises, simulations, and signal analysis implementations for the **COU07506 Digital Signal Processing** course.

## 📋 Table of Contents
- [Overview](#overview)
- [Tools & Libraries](#tools--libraries)
- [Repository Structure](#repository-structure)
- [Lab Directory](#lab-directory)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [License](#license)

## 📖 Overview
This repository (`COU07506-labs`) contains Python scripts, Jupyter Notebooks, datasets, and lab reports completed as part of my Digital Signal Processing coursework. Each lab explores practical signal generation, spectral analysis, and digital filter design.

## 🛠️ Tools & Libraries
* **Language:** Python 3.x
* **Core Libraries:**
  * `NumPy` – Array manipulation and mathematical operations
  * `SciPy` (`scipy.signal`, `scipy.fft`) – Filtering, convolution, and spectral transforms
  * `Matplotlib` – Plotting time-domain waveforms, frequency spectra, and pole-zero diagrams
  * `Librosa` / `SoundFile` *(optional)* – Audio signal loading and processing
* **Environment:** Jupyter Notebook / VS Code

## 📁 Repository Structure

```text
COU07506-labs/
├── Lab-01-Signal-Generation/
│   ├── src/
│   │   └── signal_operations.py
│   ├── notebooks/
│   │   └── lab01_analysis.ipynb
│   ├── outputs/
│   │   └── waveform_plot.png
│   └── README.md
├── Lab-02-Fourier-Analysis/
│   └── ...
├── data/                    # Shared audio (.wav) or sample signal files
├── requirements.txt         # Python dependencies
└── README.md
```

## 📂 Lab Directory

| Lab # | Topic / Title | Key Concepts Covered | Directory |
| :--- | :--- | :--- | :--- |
| **Lab 01** | Signal Generation & Operations | Discrete-time signals, time-shifting, scaling, convolution | `[./Lab-01-Signal-Generation](./Lab-01-Signal-Generation)` |
| **Lab 02** | Fourier Analysis | Discrete Fourier Transform (DFT), Fast Fourier Transform (FFT) | `[./Lab-02-Fourier-Analysis](./Lab-02-Fourier-Analysis)` |
| **Lab 03** | Z-Transform & System Analysis | Poles, zeros, stability, frequency response (`freqz`) | `[./Lab-03-Z-Transform](./Lab-03-Z-Transform)` |
| **Lab 04** | FIR Filter Design | Windowing methods (Hamming, Hanning, Blackman, `firwin`) | `[./Lab-04-FIR-Filters](./Lab-04-FIR-Filters)` |
| **Lab 05** | IIR Filter Design | Butterworth, Chebyshev filters, bilinear transformation | `[./Lab-05-IIR-Filters](./Lab-05-IIR-Filters)` |

*(Update the table rows and folder links above as you upload new labs.)*

## 🚀 Getting Started

### Prerequisites
Ensure you have **Python 3.8+** installed. It is recommended to use a virtual environment.

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com
   cd COU07506-labs
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate        # On Linux/macOS
   venv\Scripts\activate           # On Windows
   ```
3. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```
   *(Or install directly via `pip install numpy scipy matplotlib jupyter`)*

## 💻 Usage

**Running Python scripts:**
```bash
cd Lab-01-Signal-Generation/src
python signal_operations.py
```

**Running Jupyter Notebooks:**
```bash
jupyter notebook
```
Navigate to the desired lab's `notebooks/` folder and open the `.ipynb` file.

## 📝 License
This project is open-source and available under the [MIT License](LICENSE).

