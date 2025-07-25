Welcome to the Physics-Informed-Neural-Network wiki!

Here we can add papers link for future reference.

# [Hamiltonian Neural Networks approach to fuzzball geodesics](https://arxiv.org/pdf/2502.20881)

**Authors:** Andrea Cipriani, Alessandro De Santis, Giorgio Di Russo, Alfredo Grillo, Luca Tabarroni  
**arXiv:** 2502.20881 [v3] (last revised July 16 2025):contentReference[oaicite:1]{index=1}  
**Journal reference:** Phys. Rev. D 112 (2025) 026018

---

## 🔍 Abstract
The authors implement **Hamiltonian Neural Networks (HNNs)** to solve Hamilton’s equations for a **massless probe** in the **D1‑D5 circular fuzzball** background. They analyze both **planar (equatorial)** and **non‑planar geodesics**, including **unstable critical trajectories**, and show that HNNs match the accuracy of standard integrators while outperforming them in unstable regimes:contentReference[oaicite:2]{index=2}.

---

## 1. Introduction
- HNNs are physics-informed neural networks designed to **learn solutions to Hamilton’s equations directly**, enforcing conservation laws in the architecture and loss.
- Unlike standard integrators, HNNs provide a **continuous-time analytic solution**, and handle unstable dynamics more robustly without error accumulation over time:contentReference[oaicite:3]{index=3}.
- This work is among the **first uses of HNNs in string theory contexts**, focusing on qualitative benchmarking rather than new physical insight.

---

## 2. Physical Setup: D1‑D5 circular fuzzball
- Study of **massless geodesics** (null geodesics) in the **horizonless, smooth** fuzzball geometry emerging from D1‑D5 branes in string theory.
- The Hamiltonian governing motion is derived via standard Legendre transform of the Lagrangian, with **cyclic coordinates** yielding conserved momenta:contentReference[oaicite:4]{index=4}.

---

## 3. HNN Methodology
- The neural network takes **time** as input and outputs the phase‑space coordinates `(q(t), p(t))`, constrained to satisfy Hamilton’s equations via a **dynamical loss**.
- An **energy‑conservation term** in the loss further stabilizes training, supplemented by architectural preconditioning to encode symmetries and constraints:contentReference[oaicite:5]{index=5}.

---

## 4. Results

### 4.1 Planar Geodesics
- Three regimes: **sub‑critical**, **critical**, and **over‑critical** (based on impact parameter).
- HNN achieves **errors lower than Euler**, and **comparable to RK45**, but with **superior stability in the critical regime**.

### 4.2 Preconditioning Strategy
- For stiff variables (e.g., near-critical radial motion), adding a known offset function improves training efficiency and performance:contentReference[oaicite:6]{index=6}.

### 4.3 Non‑Planar (3D) Critical Geodesics
- In fully 3D critical trajectories, standard integrators fail due to instability.
- HNNs reliably reproduce the exact geodesic in 3D space—even in long‑time evolution scenarios:contentReference[oaicite:7]{index=7}.

---

## 5. Discussion & Outlook
- **Key message:** HNNs provide **analytic-in-time**, **accurate**, and **robust** solutions for both stable and unstable geodesics, with performance independent of regime stability.
- Method is **model-independent**, allowing constraints or known symmetries to be built in via loss or preconditioning.
- Outlook includes tackling **more complex geometries** like D1‑D5‑P fuzzballs and eventually studying **quasi-normal modes** without an exact ground truth:contentReference[oaicite:8]{index=8}.

---

## 📌 Summary Table

| Aspect                   | Highlights |
|--------------------------|------------|
| **Technique**            | Hamiltonian Neural Networks solving first-order Hamilton’s equations |
| **System Under Study**   | Massless null geodesics in D1‑D5 fuzzball geometry |
| **Regimes Tested**       | Sub-critical, critical, over-critical (both planar and non-planar) |
| **Baselines**            | Euler (symplectic), RK45 |
| **HNN Advantages**       | Continuous-time analytic solution; stable even for unstable dynamics; energy conservation; preconditioning support |
| **Limitations**          | Purely methodological here; application to richer geometries remains future work |

---

## ✅ Take‑away
This paper demonstrates the **potential of HNNs to outperform standard numerical integrators** in solving geodesic motion in complex gravitational backgrounds—especially in **unstable regimes** where error accumulation is problematic. The approach is promising for future applications in **string‑theoretic geometries** and more general dynamical systems.


# [A new approach and code for spinning black holes in modified gravity](https://arxiv.org/pdf/2212.07293)

**Authors:** Amélie Algeri, Thomas P. Sotiriou, and Marco Crisostomi  
**arXiv:** 2212.07293 • December 2022  
**Context:** Scalar-Tensor Theories, Horndeski & Beyond-Horndeski Gravity

---

## 🧠 Core Idea
- Presents a new **numerical framework** to construct **spinning black hole (BH) solutions** in **shift-symmetric scalar-tensor theories** (e.g. Horndeski gravity).
- Unlike previous perturbative or analytical approaches, this method solves the **full, nonlinear field equations**.

---

## 🛠️ Methodology
- Based on a **3+1 decomposition** of spacetime with **axisymmetric ansatz**.
- Adopts **radial compactification** to handle BH asymptotics and **pseudo-spectral methods** to achieve high precision.
- Code is general and modular, able to handle a **variety of scalar-tensor models**.

---

## 📊 Results
- Demonstrates existence of **rotating black hole solutions** with non-trivial scalar fields (i.e. "hair") for several theories beyond GR.
- Finds deviations from the Kerr solution in both metric and scalar field configurations.
- Offers strong numerical evidence that **regular, asymptotically flat, rotating BHs** exist in large regions of parameter space.

---

## 💡 Highlights
| Feature                   | Description |
|--------------------------|-------------|
| **Theory**               | Shift-symmetric scalar-tensor gravity |
| **BH Type**              | Rotating (non-Kerr) |
| **Method**               | Full nonlinear solver (non-perturbative) |
| **Tool**                 | Custom numerical code using pseudo-spectral methods |
| **Validation**           | Matches known solutions in GR limit |

---

## 🧭 Future Directions
- Extend to dynamical spacetime simulations and BH mergers.
- Analyze observational signatures (e.g. shadows, gravitational waves).
- Public release of code to support broader model testing.

---

## ✅ Takeaway
This work bridges the gap between **numerical relativity and modified gravity**, allowing researchers to explore spinning BH solutions in full generality beyond GR, and paves the way for strong-field tests of gravity.


