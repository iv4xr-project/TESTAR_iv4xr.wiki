## Reinforcement Learning framework
The Reinforcement Learning (RL) framework of TESTAR allows users to develop and configure smarter action selections mechanisms on top of the [State Model](https://github.com/iv4xr-project/TESTAR_iv4xr/wiki/State-Model-and-OrientDB-instructions) by automatically calculate and assign reward values and learn from the previously executed transitions.

The module of the RL framework consists on:
* **PolicyFactory** to select an action from a list of executable abstract actions. The users can implement their customized policies, but TESTAR offers a set of policies by default:  
`GreedyPolicy:` selects the action with the highest Q-value.  
`EpsilonGreedyPolicy:` applies the greedy policy with a chance of one minus Epsilon and selects a random action with chance Epsilon.  
`EpsilonGreedyAndBoltzmannDistributedExplorationPolicy:` applies the greedy policy with a chance of one minus Epsilon and applies the Boltzmann-distributed exploration policy with chance Epsilon.  
`BoltzmannDistributedExplorationPolicy:` selects an action based on a probability. The probability is a function of the Q-value and temperature. After an action is executed, the decay rate is adjusted.  