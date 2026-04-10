# ⚡ Decentralized Energy Markets: Smart Neighborhood Digital Twin

![Vensim](https://img.shields.io/badge/Modeling-Vensim_PLE-blue)
![Domain](https://img.shields.io/badge/Domain-System_Dynamics-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📖 Overview
This repository contains a **Cyber-Physical Digital Twin** built to simulate the complex dynamics of decentralized energy markets within a smart residential neighborhood. The model addresses the "Duck Curve" phenomenon by evaluating how peer-to-peer (P2P) energy trading, community battery storage, and dynamic pricing interact to stabilize local power grids.

Additionally, the model includes a **Geopolitical Stress Test** module to simulate system resilience against sudden macroeconomic shocks, such as forced electrification resulting from international LPG gas shortages.

This project was developed for the *Industrial and Social Application of Digital Twins* course at **Visvesvaraya National Institute of Technology (VNIT), Nagpur**.

---

## 👥 Team Members
* **Sarvambh Sangle**
* **Vedant Shelke**
* **Rushikesh Injewad**
* **Kshitij Shankhwar**

---

## ✨ Key Features
1. **Physical Energy Constraints:** Real-time modeling of solar power generation vs. human consumption curves.
2. **Community Battery Arbitrage:** Charge/discharge logic bounded by strict 500 kWh hardware capacity limits.
3. **Automated P2P Market:** A dynamic pricing algorithm that shifts local electricity rates (₹3 to ₹6) based on real-time surplus or scarcity, mimicking blockchain-based smart contracts.
4. **ESG & Environmental Impact:** Live tracking of kilograms of $CO_2$ emissions prevented by avoiding the carbon-heavy main city grid.
5. **Geopolitical Stress Testing:** A parallel scenario simulation (`Crisis_Scenario`) that injects a permanent 50 kW demand shock at Hour 72 to simulate an LPG supply chain failure.

---

## 🏗️ System Architecture
The System Dynamics model is structurally divided into three interconnected layers:
* **Layer 1: The Physics (Energy Flow)** - Calculates the *Net Energy Balance* hour-by-hour using sine wave functions for sun exposure and human behavior.
* **Layer 2: The Economics (Cash Flow)** - Translates physical electrons into localized wealth accumulation vs. grid import penalties.
* **Layer 3: The Environment (Impact)** - Quantifies the sustainability metrics (Carbon emissions saved) of the microgrid.

---

## 📊 Key Findings
* **Baseline Profitability:** Under normal conditions, localized P2P trading keeps wealth within the community and drastically reduces main grid reliance during daylight hours.
* **Hardware Bottlenecks:** The simulation proved that a 500 kWh battery is insufficient for overnight survival, eventually dragging the community into financial deficit.
* **Crisis Vulnerability:** During the LPG shortage stress test, forced electrification completely overwhelmed the physical hardware, flatlining the battery and causing localized market pricing failure.

---

## 🚀 How to Run the Simulation

### Prerequisites
* [Vensim PLE](https://vensim.com/vensim-personal-learning-edition/) (Personal Learning Edition) or higher.

### Instructions
1. Clone this repository to your local machine:
   ```bash
   git clone [https://github.com/yourusername/smart-neighborhood-digital-twin.git](https://github.com/yourusername/smart-neighborhood-digital-twin.git)
