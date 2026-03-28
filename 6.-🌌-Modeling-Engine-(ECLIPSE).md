## 🧠 Core Concept

Simulates the photometric effect of a planet transiting a star.

---

## 🌟 Components

- Stellar disk  
- Limb darkening 
- Limb lengthening
- Starspots  
- Faculae  
- Planet  
- Optional moons  

---

## 📈 Output

- Synthetic light curves  

---

## 🎯 Goals

- Reproduce observed signals  
- Isolate physical phenomena  
- Enable controlled simulations  

# 📦 Dependencies and Imports

The ECLIPSE modeling engine relies on a combination of scientific libraries, custom modules, and astronomy-specific tools.

### 🔬 Scientific Computing
- `numpy`
- `matplotlib`

### 🌌 Astronomy Libraries
- `astropy`
- `sunpy`
- `lightkurve`

### 🧠 Core Simulation Modules
- `Estrela`
- `Planeta`
- `Eclipse`
- `Moon`

### 🎥 Visualization / Rendering
- `opencv (cv2)`

---

### 📊 Detailed Description

| Import | Description |
|------|------------|
| `import numpy as np` | Fundamental library for numerical computing in Python. Used for array operations, mathematical functions, and vector generation. |
| `from matplotlib import pyplot` | Data visualization library, mainly used to plot simulated light curves. |
| `from Star.Estrela import Estrela` | Custom module defining the `Estrela` class, including physical and visual parameters of the simulated star. |
| `from Planet.Eclipse import Eclipse` | Module responsible for implementing the transit (eclipse) simulation logic between celestial bodies. |
| `from Planet.Planeta import Planeta` | Defines the `Planeta` class, including physical characteristics and orbital parameters. |
| `from Planet.Moon import Moon` | Handles the modeling of moons or natural satellites in the system. |
| `import cv2 as cv` | OpenCV library for image processing. Can be used for rendering or exporting simulations as videos. |
| `import astropy` | Core astronomy library in Python. Provides tools for handling units, astronomical data, and `.fits` files. |
| `from sunpy.net import Fido` | Used to query and download solar data (UV wavelengths) for stellar activity calibration. |
| `from sunpy.time import parse_time` | Handles precise time parsing and conversion for proper time-series alignment. |
| `import lightkurve` | Library used to download light curves from TESS, Kepler, and K2 missions. |