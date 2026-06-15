# 🌿🐺 Predator-Prey Dynamics Simulation (Lotka-Volterra Model)

## 📈 Overview

This project simulates the classic ecological interaction between two species, the **Prey (Rabbits)** and **Predators (Wolves)**, using the continuous Lotka-Volterra predator-prey model.

The simulation provides a real-time, interactive visualization of populations evolving over time, allowing users to observe classic oscillating predator-prey cycles in a dynamic 3D environment.

### 📚 Technical Stack

*   **HTML/CSS/JavaScript:** Core structure and logic.
*   **Three.js:** Used for the 3D rendering of the environment and the animated animal models (Rabbits and Wolves).
*   **Chart.js:** Used for plotting the population trends (Prey vs. Predator) over time.
*   **KaTeX/MathJax:** Used to display the underlying differential equations mathematically.

## 🔬 The Mathematics of the Model

The dynamics of the two populations ($P$: Prey, $Q$: Predator) are governed by the following coupled first-order differential equations (Lotka-Volterra system):

*   **Prey Population ($\frac{dP}{dt}$):**
    $$\frac{dP}{dt} = \alpha P - \beta P Q$$
*   **Predator Population ($\frac{dQ}{dt}$):**
    $$\frac{dQ}{dt} = \delta P Q - \gamma Q$$

Where:

| Parameter | Description | Role |
| :---: | :--- | :--- |
| $\alpha$ | Prey reproduction rate | Natural growth of prey in the absence of predators. |
| $\beta$ | Predation rate | Rate at which predators deplete prey. |
| $\delta$ | Predation efficiency | Rate at which predators reproduce based on prey consumption. |
| $\gamma$ | Predator death rate | Natural decay/death rate of predators. |

## 🎮 Interactive Features

The main interface provides full control over the simulation and the ecological parameters.

### **1. Controls Panel (Parameters)**

You can modify the core parameters using the sliders to observe how parameter changes affect ecosystem stability:

*   **$\alpha$ (Prey Birth):** Controls the baseline growth rate of the prey.
*   **$\beta$ (Predation):** Controls how effectively predators hunt prey.
*   **$\delta$ (Pred. Efficiency):** Controls how successful predators are at converting prey biomass into new predators.
*   **$\gamma$ (Pred. Death):** Controls the natural mortality rate of the predators.

### **2. Simulation Controls**

*   **Play/Pause/Resume:** Controls the simulation flow.
*   **Stop/Restart:** Resets the simulation to the default initial conditions.
*   **Apply Params:** Applies the current slider values and resets the simulation, allowing for controlled experimentation.
*   **Reset Camera:** Resets the 3D view to its default angle.

### **3. Visualizations**

*   **3D Environment:** Features a stylized terrain where the animated rabbits and wolves roam. The animal modeling uses Sphere and Cylinder geometries for a stylized, yet dynamic, visualization.
*   **Population Graph:** A real-time plot tracking the counts of Prey ($\text{🟠}$) and Predators ($\text{⚪}$) over the simulation time.
*   **Statistics:** Displays the current count of active rabbits and wolves, and indicates the current phase of the cycle (e.g., *Prey Bloom*, *Wolf Peak*).

## ✨ Getting Started

1.  Open the `index.html` file in a modern web browser.
2.  The simulation will start automatically in the default state.
3.  Experiment with the sliders and observe the changes in the 3D view and the population graph!

Note: The simulation uses physics-informed movement logic to calculate population changes over small time intervals ($\Delta t$).*
