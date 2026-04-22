# Butterfly-Hilltopping-ABM
Agent-based simulation of butterfly hilltopping behavior built in NetLogo. Models 100 agents moving on a 150×150 landscape with elevation defined by overlapping hills. Movement combines probabilistic hill-climbing and random steps, demonstrating how local rules lead to collective convergence at high-elevation regions.

# 🦋 Butterfly Hilltopping Model (ABM)

## 📌 Overview
This project implements a simplified **butterfly hilltopping model** using NetLogo. 
The simulation explores how agents (butterflies) move in a landscape based on elevation using a combination of deterministic and random movement.

## 🎯 Objective
To model how butterflies climb towards hilltops using probabilistic decision-making.

## ⚙️ Model Description
- 100 butterflies (agents)
- 150 × 150 grid environment
- Elevation generated using two overlapping hills
- Movement rule:
  - With probability q → move to highest elevation neighbor
  - With probability (1 − q) → move randomly

## 🎛️ Parameters
- `q` (0 to 1): controls deterministic vs random movement

## ▶️ How to Run
1. Open the `.nlogo` file in NetLogo
2. Click **Setup**
3. Click **Go**
4. Adjust slider `q` to observe behavior

## 📊 Key Features
- Hill-climbing behavior
- Stochastic movement
- Visualization with trails
- Agent convergence to high elevation areas

## 📚 Reference
Pe’er et al. (2005) – Butterfly hilltopping model

## 🛠️ Tools Used
- NetLogo
- Agent-Based Modeling (ABM)
