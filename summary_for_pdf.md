# Assignment 2 - Taxi Gymnasium Environment with Q-Learning

**Full Name:** Ali Cihan Ozdemir  
**Student ID:** 9091405  
**Course:** CSCN8020 - Reinforcement Learning Programming

---

## Project Summary

This project implements a Tabular Q-Learning agent to solve the Gymnasium Taxi-v4 environment using a strict Object-Oriented Programming architecture. The solution comprises five classes—TaxiEnvironmentManager, QLearningAgent, MetricsLogger, PlotManager, and ExperimentRunner—that together handle environment interaction, epsilon-greedy action selection, TD-based Q-value updates, metric logging, and visualization. The Q-table (500 states × 6 actions) is learned over 5,000 episodes of online interaction with the environment. Hyperparameter tuning experiments systematically vary the learning rate (alpha = 0.01, 0.001, 0.2) and exploration factor (epsilon = 0.2, 0.3) to identify the combination that maximizes cumulative reward. Python's logging module captures training progress to a persistent log file. The final trained policy achieves near-optimal performance, successfully navigating the taxi to pick up and drop off passengers while minimizing penalties.

---

## GitHub Repository Link

`https://github.com/<USRID>/CSCN8020_Assignment2`

> **Note:** Replace `<USRID>` with your actual GitHub username before submitting.

---

## Cloneable URL

`https://github.com/<USRID>/CSCN8020_Assignment2.git`

> **Note:** Replace `<USRID>` with your actual GitHub username before submitting.
