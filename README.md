# Q-Learning - Reinforcement Learning

Implementation of Q-Learning algorithm using Python.

## 📚 About Q-Learning
- Off-policy Reinforcement Learning algorithm
- Learns the optimal action-value function
- More aggressive exploration than SARSA
- Uses maximum Q-value for updates regardless of policy

## 🔄 Q-Learning Update Rule
Q(s,a) ← Q(s,a) + α[r + γ max Q(s',a') - Q(s,a)]

Where:
- α = Learning rate
- γ = Discount factor
- s = Current state
- a = Current action
- r = Reward
- s' = Next state
- max Q(s',a') = Maximum Q-value of next state

## 🛠️ Technologies Used
- Python
- Jupyter Notebook
- NumPy
- OpenAI Gym

## 🚀 How to Run
1. Clone the repository
   ```bash
   git clone https://github.com/KareenaShaik03/Q-Learning-Reinforcement-Learning.git
   ```
2. Open Jupyter Notebook
   ```bash
   jupyter notebook
   ```
3. Run Q_Learning.ipynb

## 👩‍💻 Author
**Kareena Shaik**
- GitHub: [@KareenaShaik03](https://github.com/KareenaShaik03)
