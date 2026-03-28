### 🔧 Modeling and Simulation

#### `main_para_programadores.py`
Detailed modeling of star–planet systems and synthetic light curve generation.

Supports:
- starspots  
- faculae  
- moons  

Recommended for advanced users.

---

#### `main-first-steps.ipynb`
Introductory notebook for quick simulations.

Use cases:
- visualize the impact of different phenomena  
- test configurations quickly  
- load `.fits` data  

---

#### `main-lightcurves-simulations.ipynb`
Simulates light curves using solar-based `.fits` models.

Applications:
- active region simulations  
- stellar variability studies  

---

#### `main-lightcurves-venus-cme.ipynb`
Simulation based on the Venus transit across the Sun.

Purpose:
- physically grounded validation  
- benchmark for model behavior  

---

### 📊 Signal Analysis

#### `main-fft-pca-sun-signals.ipynb`
Solar signal analysis using:
- FFT  
- PCA  

Focus: CME characterization.

---

#### `main-fft-pca-sun-and-hoststar.ipynb`
Compares:
- solar signals  
- host star signals  

Case study:
- HD189733A  

---

#### `main-find-spots.ipynb`
Detection of starspots and faculae from real observations.

Workflow:
1. Download data using `lightkurve`  
2. Build model light curve  
3. Subtract model from observed data  
4. Analyze residuals  

---

### 🔬 Model Fitting

#### `main-mcmc.ipynb`
Light curve fitting using:
- MCMC  
- parallel computing (C integration)  

Supports:
- models with and without starspots  

---

### 🌌 Main Application

#### `main-uv-lightcurves.ipynb`
Core scientific notebook of the project.

Combines:
- UV light curve analysis  
- transit modeling  
- MCMC fitting  

Goal:
- detect CME signatures in host stars  

Target system:
- **HD189733A** (star)  
- **HD189733Ab** (planet)  

---
