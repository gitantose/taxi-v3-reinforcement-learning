<h1 align="center">Taxi-v3 Reinforcement Learning</h1>

<p align="center">
  Q-Learning and Deep Q-Network comparison on the Gymnasium Taxi-v3 environment.
</p>

<p align="center">
  <img src="docs/taxi-training-curve.png" width="850" alt="Taxi-v3 training curve">
</p>

## Overview

This university exam project studies reinforcement learning on the classic Taxi-v3 benchmark. The environment requires an agent to navigate a small grid, pick up a passenger and drop them off at the correct destination while minimizing penalties and unnecessary moves.

The repository compares a tabular Q-Learning approach with a Deep Q-Network implemented in PyTorch. It includes training scripts, evaluation utilities and plotting support to compare learning behavior.

## Key Features

- Tabular Q-Learning with epsilon-greedy exploration.
- Deep Q-Network implementation with PyTorch.
- Training and evaluation scripts for both agents.
- Demo mode for visual/terminal inspection of learned behavior.
- Learning-curve generation for performance comparison.
- Original project report included in `docs/`.

## Repository Structure

- `main.py`: training entry point.
- `tabular_q_learning.py`: tabular Q-Learning agent.
- `dqn.py`: Deep Q-Network implementation.
- `test.py`: evaluation and plotting utilities.
- `utility.py`: shared helpers.
- `docs/`: report and training screenshot.

## Installation

```bash
python -m pip install -r requirements.txt
```

## Run

Train both agents:

```bash
python main.py
```

Run selected configurations:

```bash
python main.py --episodes_tab 7000 --episodes_dqn 1500
python main.py --demo tab
python main.py --demo dqn
python test.py --agent tab --plot
```

## Data

No external dataset is required. Taxi-v3 is provided directly by Gymnasium.
