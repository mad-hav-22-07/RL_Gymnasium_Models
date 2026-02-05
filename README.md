# Reinforcement Learning Algorithms Implementation

This repository contains implementations of various Reinforcement Learning (RL) algorithms using PyTorch and Gymnasium. The project is organized into Jupyter notebooks, each focusing on a specific algorithm and environment pair.

## 📂 Directory Structure

```
/
├── notebooks/                  # Jupyter Notebooks containing RL implementations
│   ├── dqn_cartpole.ipynb
│   ├── sac_mountaincar_continuous.ipynb
│   ├── monte_carlo_frozenlake.ipynb
│   ├── q_learning_taxi.ipynb
│   ├── sarsa_frozenlake.ipynb
│   └── a2c_lunarlander.ipynb
├── results/                    # Output directory for training logs, plots, and videos (gitignored)
├── README.md                   # Project documentation
├── requirements.txt            # Python dependencies
└── .gitignore                  # Git ignore rules
```

## 🚀 Installation

1.  **Clone the repository** (if applicable) or navigate to the project directory.

2.  **Create a virtual environment** (recommended):

    ```bash
    python -m venv venv
    # Activate on Windows
    .\venv\Scripts\Activate
    # Activate on macOS/Linux
    source venv/bin/activate
    ```

3.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

## 🧠 Algorithms & Environments

| Algorithm                        | Environment                | Notebook                           | Description                                                                                |
| :------------------------------- | :------------------------- | :--------------------------------- | :----------------------------------------------------------------------------------------- |
| **Deep Q-Network (DQN)**         | `CartPole`                 | `dqn_cartpole.ipynb`               | Value-based method leveraging deep neural networks to approximate Q-values.                |
| **Soft Actor-Critic (SAC)**      | `MountainCarContinuous-v0` | `sac_mountaincar_continuous.ipynb` | Off-policy actor-critic method maximizing a trade-off between expected return and entropy. |
| **Monte Carlo**                  | `FrozenLake`               | `monte_carlo_frozenlake.ipynb`     | Learning from complete episodes of experience without bootstrapping.                       |
| **Q-Learning**                   | `Taxi`                     | `q_learning_taxi.ipynb`            | Off-policy TD control algorithm to find the best action to take given the current state.   |
| **SARSA**                        | `FrozenLake` (Slippery)    | `sarsa_frozenlake.ipynb`           | On-policy TD control algorithm (State-Action-Reward-State-Action).                         |
| **Advantage Actor-Critic (A2C)** | `LunarLander`              | `a2c_lunarlander.ipynb`            | Synchronous deterministic policy gradient method with parallel environments.               |

## 🛠️ Usage

1.  Navigate to the `notebooks/` directory.
2.  Launch Jupyter Notebook or Jupyter Lab:
    ```bash
    jupyter notebook
    ```
3.  Open the desired notebook and run the cells to train and visualize the agents.

## 📦 Dependencies

Major libraries used:

- `gymnasium`: Standard API for reinforcement learning environments.
- `torch`: PyTorch for deep learning.
- `numpy`: Numerical computing.
- `matplotlib` & `seaborn`: Visualization.
- `pandas`: Data manipulation.
