# Assignment 2 - Taxi Gymnasium Environment with Q-Learning

**Full Name:** Ali Cihan Ozdemir  
**Student ID:** 9091405  
**Course:** CSCN8020 - Reinforcement Learning Programming

---

## Project Summary

This project implements a Tabular Q-Learning agent to solve the **Taxi-v4** environment from the Gymnasium library. The implementation follows strict Object-Oriented Programming (OOP) principles, with separate classes for environment management, agent logic, metrics logging, plotting, and experiment orchestration. Hyperparameter tuning experiments are conducted on the learning rate (`alpha`) and exploration factor (`epsilon`) to identify the optimal configuration for maximizing cumulative reward.

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/AliCihan/CSCN8020_Assignment2.git
   cd CSCN8020_Assignment2
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook assignment2_qlearning.ipynb
   ```

4. Run all cells sequentially (`Cell` > `Run All`) to reproduce the training, experiments, and visualizations.

---

## Files in This Repository

| File | Description |
|---|---|
| `assignment2_qlearning.ipynb` | Main Jupyter Notebook with theory, OOP implementation, training, experiments, and visualizations |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Git ignore rules for virtual environments and cache files |
| `README.md` | This documentation file |
| `summary_for_pdf.md` | Summary text for Brightspace PDF submission |
| `qlearning_experiments.log` | Training log file (generated at runtime) |

---

## Q-Learning OOP Implementation

The implementation is structured into five classes:

- **`TaxiEnvironmentManager`** — Wraps the Gymnasium `Taxi-v4` environment. Handles `gym.make()`, `reset()`, `step()`, and state decoding via `env.unwrapped.decode()`.
- **`QLearningAgent`** — Maintains a 500×6 Q-table as a NumPy array. Implements epsilon-greedy action selection and the Q-Learning update rule: `Q(s,a) ← Q(s,a) + α[r + γ max_a' Q(s',a') − Q(s,a)]`.
- **`MetricsLogger`** — Records episode-level metrics (episode number, steps taken, total reward) and provides a Pandas DataFrame view of results.
- **`PlotManager`** — Static methods for generating Matplotlib visualizations: reward per episode, steps per episode, moving average, and multi-experiment comparison plots.
- **`ExperimentRunner`** — Orchestrates the training loop, logging progress at intervals, and supports evaluation mode (epsilon = 0).

---

## Repository Link

`https://github.com/AliCihan/CSCN8020_Assignment2.git`
