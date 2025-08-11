**Reasoning and Decision Making under Uncertainty**

## Portfolio Exam 3: Reinforcement Learning BlackJack Player

This project implements a Q-Learning agent  and SARSA to play BlackJack, exploring decision-making under uncertainty through reinforcement learning techniques.

**Overview**

The implementation features a comprehensive BlackJack environment with Q-Learning algorithms that learn optimal playing strategies through trial and error. The agent learns to make decisions (hit, stand, double down, split) based on the current game state and expected future rewards.

**Dependencies**

Please install the following packages:

```bash
pip install numpy matplotlib
```

Additional modules used (built-in Python libraries):
 * `random`
 * `collections`
 * `pickle`
 * `os`
 * `typing`
 * `enum`
 * `dataclasses`
 * `json`

**File Structure**

* Main implementation files contain the complete BlackJack environment and Q-Learning agent
* Training and evaluation scripts for running experiments
* Visualization modules for performance analysis

**Key Components**

1. **BlackJack Environment**
   * Complete game simulation with standard BlackJack rules
   * Support for actions: hit, stand, double down, split
   * Configurable rule variations (dealer hits soft 17, double after split)
   * State representation includes player hand, dealer card, and game conditions

2. **Q-Learning Agent**
   * Implements classic Q-Learning algorithm with epsilon-greedy exploration
   * Maintains Q-table for state-action value estimates
   * Adaptive learning rate and exploration decay

3. **SARSA Agent**
   * Implements classic Q-Learning algorithm with epsilon-greedy exploration
   * Maintains Q-table for state-action value estimates
   * Adaptive learning rate and exploration decay

4. **State Management**
   * Efficient state encoding for game situations
   * Handles complex scenarios like splitting and multiple hands

5. **Training System**
   * Episode-based training with progress tracking
   * Performance metrics collection during training
   * Model saving and loading capabilities

6. **Evaluation Framework**
   * **Performance Metrics**: Win rate, average reward, strategy analysis
   * **Visualization**: Training progress plots and strategy heatmaps
   * **Comparison**: Performance against basic strategy and random play
   * **Statistical Analysis**: Confidence intervals and significance testing

7. **Configuration Management**
   * Handles hyperparameter settings and rule variations
   * User-configurable training parameters and environment settings

**Configuration**

**Training Episodes**
For each Q-Learning implementation, you can modify the number of training and testing episodes in the function call:

```python
# Example function call with custom episodes
agent.train(env, episodes=500000)   # Changing the number of training episodes
results = agent.evaluate(env, episodes=10000)  # Changing the number of test episodes
```

**Rule Variations**
The implementation supports two key BlackJack rule variations that can be enabled in the environment:

```python
# Enable rule variations
environment = BlackJackEnvironment(
    dealer_stands_soft17=True,    # Dealer stands on soft 17
    double_after_split=True     # Allow doubling after splitting
)
```

**Usage**

```python
# 1. Setup Environment: Configure the BlackJack environment with desired rule settings
env = BlackJackEnvironment(
    dealer_hits_soft17=True,    # Here you can enable/disable dealer hits soft 17
    double_after_split=True     # Here you can enable/disable double after split
)

# 2. Initializing Q-Learning Agent
agent = QLearningAgent(
    learning_rate=0.1,          # Here you can adjust the learning rate
    discount_factor=0.95,       # Here you can adjust the discount factor
    epsilon=0.1                 # Here you can adjust the exploration rate
)

# 3. Train Agent: Run Q-Learning algorithm with specified training episodes
training_stats = agent.train(env, episodes=500000)  # User can change training episodes

# 4. Evaluate Performance: Test the trained agent over multiple episodes
results = agent.evaluate(env, episodes=10000)  # User can change evaluation episodes

# 5. Analyze Results: Use built-in visualization tools
agent.plot_training_progress(training_stats)
agent.visualize_strategy()
```

**Output**

The implementation provides:
 * Training progress metrics
 * Win/loss statistics
 * Strategy convergence analysis
 * Visual performance charts
 * Exportable model states

**Acknowledgement**

Submitted by Riya Biju (10000742)

Thanks to the course instructor Prof Dr. Frank Deizner for providing insightful lectures on Reasoning and Decision Making under Uncertainty.
