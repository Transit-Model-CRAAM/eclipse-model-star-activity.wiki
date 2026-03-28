
# Project Architecture

The project is structured into three main layers:

---

## 1. Modeling Layer
- Star–planet system simulation  
- Transit modeling  
- Stellar activity (spots, faculae, CMEs)

---

## 2. Analysis Layer
- FFT (frequency domain analysis)  
- PCA (dimensionality reduction)  
- Residual analysis  

---

## 3. Inference Layer
- MCMC fitting  
- Parameter estimation  
- Uncertainty quantification  

---

## ⚙️ Technologies

- Python → core logic  
- Jupyter → experimentation  
- C → performance-critical routines  

---

## 📁 Current Structure

- `.ipynb` → exploratory workflows  
- `.py` → structured modeling  
- `.c` → MCMC acceleration  

---

## 🧭 Overview

The ECLIPSE project integrates:
- astrophysical modeling  
- signal processing  
- statistical inference  

The following diagrams illustrate how these components interact.

---

# 📊 System Diagrams

This section presents the main diagrams of the **ECLIPSE Project**, providing a structured understanding of its architecture, workflows, and core components.

---

## 🧠 Class Diagram

<img width="1142" height="591" alt="fig-eclipse-classe-v2" src="https://github.com/user-attachments/assets/6653657e-6a20-4bb0-8184-488ddbb250b0" />

### 📌 Description

The class diagram represents the core object-oriented structure of the ECLIPSE modeling engine.

### 🔑 Key Components

- **`Estrela` (Star)**  
  Represents the host star, including physical properties such as radius, intensity distribution (e.g., limb darkening), and surface features like starspots and faculae.

- **`Planeta` (Planet)**  
  Encapsulates the physical and orbital parameters of the transiting planet, such as radius, orbital period, and position.

- **`Eclipse`**  
  Central class responsible for simulating the transit event. It integrates the star and planet models to compute the resulting light curve.

- **`Moon`**  
  Optional component representing natural satellites, allowing more complex system simulations.

### 🧩 Relationships

- The `Eclipse` class orchestrates the interaction between `Estrela`, `Planeta`, and `Moon`.
- The `Planeta` and `Moon` depend on orbital dynamics to determine their position over time.
- The `Estrela` provides the photometric baseline and surface variability.

### 🎯 Purpose

This structure enables:
- modular simulations  
- extensibility (e.g., adding new phenomena)  
- separation between physical modeling and simulation logic  

---

## 👤 Use Case Diagram

<img width="894" height="673" alt="fig-casos-uso" src="https://github.com/user-attachments/assets/2806d20e-45b3-4f8f-9fed-9f513b1f9633" />

### 📌 Description

The use case diagram illustrates how users interact with the ECLIPSE system and its main functionalities.

### 👥 Actors

- **Researcher / User**  
  Primary actor responsible for configuring simulations and analyzing results.

---

### ⚙️ Main Use Cases

- **Generate Synthetic Light Curves**  
  Create modeled light curves based on star–planet configurations.

- **Load Observational Data**  
  Import real light curves (e.g., from TESS/Kepler via `lightkurve`).

- **Run Transit Simulation**  
  Execute the ECLIPSE model to simulate transit events.

- **Analyze Signals (FFT / PCA)**  
  Extract frequency and structural patterns from the data.

- **Fit Model (MCMC)**  
  Adjust model parameters to match observational data.

---

### 🎯 Purpose

This diagram clarifies:
- the system’s main capabilities  
- user interaction flow  
- how different modules support scientific analysis  

---

## 🔄 Sequence Diagram

<img width="1349" height="737" alt="fig-diagrama-sequencia" src="https://github.com/user-attachments/assets/7a2ca64a-28f4-4650-a4eb-19dd00d167f9" />

### 📌 Description

The sequence diagram represents the temporal flow of operations during a typical simulation and analysis pipeline.

---

### 🔁 Execution Flow

1. **User Input / Configuration**
   - Define star, planet, and simulation parameters  

2. **Model Initialization**
   - Instantiate `Estrela`, `Planeta`, and optional `Moon`  

3. **Transit Simulation**
   - The `Eclipse` class computes the light curve over time  

4. **Data Processing**
   - Normalize and preprocess the generated or observed data  

5. **Signal Analysis**
   - Apply FFT and PCA to extract features  

6. **Model Fitting (Optional)**
   - Run MCMC to optimize parameters  

7. **Output Generation**
   - Produce plots, metrics, and final results  

---

### ⏱️ Key Characteristics

- Sequential and modular execution  
- Clear separation between:
  - simulation  
  - analysis  
  - inference  

---

### 🎯 Purpose

This diagram helps to:
- understand execution order  
- identify integration points between modules  
- guide refactoring and pipeline optimization  

---

## 🚀 Final Notes

Together, these diagrams provide:

- **Structural view** → Class Diagram  
- **User interaction view** → Use Case Diagram  
- **Execution flow view** → Sequence Diagram  

They are essential for:
- onboarding new contributors  
- guiding refactoring efforts  
- supporting scientific communication  