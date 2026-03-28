# ECLIPSE Project

Welcome to the **ECLIPSE Project Wiki**.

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

## 🛠️ Project Architecture

The project is organized as a collection of:
- Python scripts (`.py`) for structured modeling  
- Jupyter notebooks (`.ipynb`) for experimentation and analysis  
- C scripts for performance-critical MCMC computations  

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
