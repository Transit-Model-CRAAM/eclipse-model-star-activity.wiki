# ECLIPSE Project

Welcome to the **ECLIPSE Project Wiki**.

ECLIPSE is a scientific and computational framework for analyzing stellar light curves using the transit method, with a focus on detecting:
- Starspots  
- Faculae  
- Coronal Mass Ejections (CMEs)  

## 🔎 Overview

The ECLIPSE project provides tools to:
- Simulate star–planet systems and light curves  
- Analyze stellar activity signals  
- Fit physical models to observational data  

It combines:
- Physical modeling  
- Signal processing (FFT, PCA)  
- Statistical inference (MCMC)  

---

## 🚀 What This Project Offers

- Physical modeling of star–planet systems  
- Light curve simulation and analysis  
- Signal processing (FFT, PCA)  
- Statistical inference using MCMC  
- High-performance computation with C integration  

---

## 🧭 Quick Navigation

- 👉 [Getting Started](Getting-Started)
- 🛠️ [Project Architecture](Project-Architecture)
- 🔬 [Scientific Background](Scientific-Background)
- ⚙️ [Modeling Engine](Modeling-Engine-(ECLIPSE))
- 📊 [Signal Processing](Signal-Processing-(FFT-&-PCA))
- 🔁 [MCMC Engine](MCMC-Engine)
- 📦 [Data Pipeline](Data-Pipeline)

---

## 🌌 Main Scientific Target

- Star: **HD189733A**  
- Planet: **HD189733Ab**

---

## 📌 Project Origins

- Model: Valio (2003)  
- Python Refactor: Beatriz Duque  
- MCMC + Parallelization: Pinho, Duque, Valio  

---

## 💡 Philosophy

ECLIPSE bridges:
- Astrophysics  
- Data Science  
- High-performance computing  

Designed for both **research** and **exploratory analysis**.


Welcome to the **ECLIPSE Project Wiki**.

This project focuses on the analysis of stellar light curves using the transit method, with emphasis on detecting and characterizing:
- Starspots  
- Faculae  
- Coronal Mass Ejections (CMEs)  

The project is based on the **ECLIPSE model** (Valio, 2003), later refactored into Python and extended with MCMC and parallel computing techniques.

---

## 📚 Table of Contents

- [Overview](#overview)
- [Project Architecture](#project-architecture)
- [Scripts Guide](#scripts-guide)
  - [Modeling and Simulation](#modeling-and-simulation)
  - [Signal Analysis](#signal-analysis)
  - [Model Fitting](#model-fitting)
  - [Main Application](#main-application)
- [Scientific Scope](#scientific-scope)
- [How to Use](#how-to-use)

---



---

## 🧱 Project Architecture

The project is organized as a collection of:
- Python scripts (`.py`) for structured modeling  
- Jupyter notebooks (`.ipynb`) for experimentation and analysis  
- C scripts for performance-critical MCMC computations  

---

## 📂 Scripts Guide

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

## 🔬 Scientific Scope

This project enables:
- Study of stellar activity through transit photometry  
- Simulation of astrophysical signals  
- Detection of subtle variations in light curves  

It is suitable for:
- research in exoplanets  
- stellar physics  
- signal processing applications in astrophysics  

---

## ▶️ How to Use

Depending on your goal:

**Quick exploration**
- Start with: `main-first-steps.ipynb`

**Signal analysis**
- Use: FFT/PCA notebooks

**Real data analysis**
- Use: `main-find-spots.ipynb`

**Model fitting**
- Use: `main-mcmc.ipynb`

**Full pipeline / research**
- Use: `main-uv-lightcurves.ipynb`

---

## 💡 Notes

- Some scripts depend on `.fits` files  
- MCMC performance relies on C integrations  
- Notebooks may contain experimental code — prefer `.py` for production use  

---

## 🚀 Next Steps (Suggested)

- Modularize notebooks into reusable Python packages  
- Add unit tests for core functions  
- Standardize data pipelines  
- Improve reproducibility (configs, seeds, environments)  