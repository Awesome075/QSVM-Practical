# Quantum Kernel SVM (QSVM) - Practical Exam

Implementation of a 3-class **Quantum Kernel Support Vector Machine (QSVM)** on the Palmer Penguins dataset using **PennyLane** and **scikit-learn**.

## Overview
- **Dataset:** Palmer Penguins (`seaborn`), 333 valid samples across 3 species (*Adelie*, *Chinstrap*, *Gentoo*), 4 numerical features scaled to $[0, \pi]$.
- **Feature Map:** 4-qubit ZZ-entangling circuit (`H` -> `RZ` -> `CNOT-RZ-CNOT` chain) mapping features into a 16-dimensional Hilbert space.
- **Kernel Computation:** Fidelity overlap $K(x_i, x_j) = |\langle \phi(x_j) | \phi(x_i) \rangle|^2$ computed via $O(N)$ statevector extraction (`qml.state()`) and vectorized matrix multiplication.
- **Classifier:** `SVC(kernel="precomputed")` (One-vs-One multi-class), benchmarked against a classical RBF SVM.

## Results
- **Quantum Kernel SVM Test Accuracy:** `98.20%` (111 test samples)
- **Visualizations:** Quantum circuit diagram and class-sorted Quantum Gram Matrix heatmap included in the notebook.