# Mean-field Firing-Rate Equations from Spiking Networks

## 📘 Companion Notebooks for the Tutorial Article:
**_Mean-field firing-rate equations from spiking networks: A mathematical tutorial on exact neural mass models_**

This repository provides a collection of interactive Jupyter notebooks designed to accompany the tutorial article on the mathematical foundations of **exact neural mass models (ENMMs)**. These notebooks walk the reader through the analytical techniques, symbolic derivations, and numerical simulations that underlie the MPR framework and its generalizations.

---

## 📂 Repository Structure

### 📁 `00_intro_complex_analysis.ipynb`
A conceptual and visual introduction to complex analysis techniques used in ENMMs, including Möbius transformations and contour integrals.

### 📁 `01_exercises.ipynb`
First set of hands-on exercises exploring Lorentzian profiles, normalization, and analytic continuation in the context of spiking neurons.

### 📁 `02_exercises.ipynb`
Focuses on the application of the residue theorem and the derivation of exact expressions for the macroscopic firing rate \( r(t) \) and mean voltage \( v(t) \).

### 📁 `03_exercises.ipynb`
Connects the microscopic dynamics of QIF neurons to the macroscopic MPR model using symbolic tools such as SymPy.

### 📁 `MPR_exact_mean_field_derivation.ipynb`
A complete symbolic derivation of the MPR equations using complex analysis and algebraic manipulation, including visual explanations of the reduction steps.

### 📁 `enmm_mpr_sinusoidal_input.ipynb`
Numerical simulation of the MPR equations under sinusoidal external input, with extensions to excitatory-inhibitory networks.

---

## 🧠 About the Model

The notebooks build upon the MPR reduction:
$$
\begin{aligned}
\dot{r}(t) &= \frac{\Delta}{\pi} + 2 r(t) v(t), \\
\dot{v}(t) &= v^2(t) - \pi^2 r^2(t) + \bar{\eta} + I_0 + J s(t), \\
\tau_s \dot{s}(t) &= -s(t) + r(t),
\end{aligned}
$$
as well as its extension to networks of excitatory and inhibitory populations.

**_Reference_**

Montbrió, E., Pazó, D., & Roxin, A. (2015). Macroscopic description for networks of spiking neurons. Physical Review X, 5(2), 021028.
[https://journals.aps.org/prx/abstract/10.1103/PhysRevX.5.021028]

---

## ⚙️ Environment Setup

To ensure compatibility, you can create a local environment using the following file:

```bash
conda env create -f environment.yml
conda activate enmm_env