# \# Smart Campus Emergency Evacuation

# \### Agent-Based Modeling (ABM) and Monte Carlo Simulation

# 

# \## Project Overview

# 

# This project develops an educational, grid-based Agent-Based Model (ABM) to simulate student evacuation from a university hall during an emergency.

# 

# The simulation investigates how population size, the number of available exits, and exit-assignment strategies affect total evacuation time and congestion.

# 

# Monte Carlo experiments are used to evaluate variability across repeated simulation runs, while statistical tests and confidence intervals support comparisons between scenarios.

# 

# \## Research Question

# 

# How do population size, number of exits, and exit-assignment strategies affect evacuation time and congestion?

# 

# \## Key Features

# 

# \- Grid-based university floor simulation

# \- Agent-Based Modeling of student movement

# \- Configurable student population sizes

# \- Simulation with 1–6 available exits

# \- Shortest-path routing using Breadth-First Search (BFS)

# \- Nearest-exit assignment strategy

# \- Load-aware exit-assignment strategy

# \- Student reaction delays and stochastic movement probabilities

# \- Exit throughput and congestion modeling

# \- Collision-free movement constraints

# \- Evacuation progress visualization

# \- Optional 2D evacuation animation

# \- Monte Carlo repeated experiments

# \- 95% confidence intervals

# \- Paired statistical hypothesis testing

# \- CSV result and 300-DPI graph exports

# 

# \## Methodology

# 

# \### 1. Floor and Environment Modeling

# A fixed university-hall layout is represented as a two-dimensional grid with walls, walkable cells, obstacles, and configurable exits.

# 

# \### 2. Student Agent Modeling

# Each student is represented as an individual agent with:

# \- A starting position

# \- A random reaction delay

# \- A movement probability

# \- An assigned exit

# 

# \### 3. Exit Assignment

# 

# Two strategies are implemented:

# 

# \- \*\*Nearest:\*\* Assigns students to minimize shortest-path distance.

# \- \*\*Load-aware:\*\* Considers path distance and a bounded estimated exit-load penalty.

# 

# Students retain their assigned destinations during a simulation run.

# 

# \### 4. Evacuation Simulation

# 

# Agents move through available grid cells toward their assigned exits. Exit throughput is limited, and agents cannot occupy the same cell.

# 

# The model records evacuation completion, elapsed simulated time, and congestion-related measures.

# 

# \### 5. Monte Carlo Experiments

# 

# Repeated runs investigate different population sizes and exit configurations using controlled random seeds.

# 

# The final experiment configuration includes:

# \- Population sizes: 500, 1,000, 1,500, and 2,000 students

# \- Exit configurations: 2, 4, and 6

# \- 30 repetitions per experimental configuration

# \- Nearest-exit routing comparisons

# \- An additional load-aware routing comparison for 1,500 students and 6 exits

# 

# \### 6. Statistical Analysis

# 

# The project calculates 95% confidence intervals and performs paired statistical hypothesis tests to compare evacuation scenarios.

# 

# \## Technologies and Libraries

# 

# \- Python

# \- Google Colab

# \- NumPy

# \- Pandas

# \- Matplotlib

# \- SciPy

# \- Python Collections and Dataclasses

# 

# \## Repository Structure

# 

# ```text

# simulation-project-main/

# │

# ├── README.md

# └── Simulation\_Modeling\_Campus\_Evacuation\_ABM\_MonteCarlo\_Project.ipynb

# ```

# 

# \## How to Run

# 

# 1\. Open \[Google Colab](https://colab.research.google.com/).

# 2\. Upload the Jupyter Notebook from this repository.

# 3\. Run the notebook cells sequentially.

# 4\. Execute the model validation section before running experiments.

# 5\. Configure `FULL\_EXPERIMENT` in the experiment section:

# &#x20;  - `False` for a compact pilot experiment.

# &#x20;  - `True` for the full Monte Carlo experiment.

# 6\. Review the generated tables, statistical comparisons, and visualizations.

# 

# The full experiment can require several minutes or longer, depending on the computing environment.

# 

# \## Limitations and Scope

# 

# \- The floor geometry and obstacles are fixed.

# \- Student movement and reaction behavior are simplified stochastic assumptions.

# \- The load-aware strategy uses an initial estimated load rather than continuous rerouting.

# \- The model is designed for educational simulation and comparative analysis.

# 

# \*\*Important:\*\* This is not a validated crowd-safety model. Its simulated evacuation times must not be used as real-world evacuation predictions or building-design recommendations.

# 

# \## Project Contributor

# 

# \*\*Abdullah Toufiq\*\*  

# ID: 0432320005101041



# \*\*Tofaz Mahmud Jehad\*\*

# ID: 0432320005101049

# \*\*Md. Foysal Hossain\*\*

# ID: 0432320005101035





# \## Institution

# 

# University of Information Technology and Sciences (UITS)  

# Department of Computer Science and Engineering

# 

# \## Course

# 

# Simulation \& Modeling Lab

