Reward functions are important, especially for ML implementations.
Reward values can be set in a Scenarios agent settings, by giving rewards to the DefenderSettings or AttackerSettings.

RewardMode can be either CUMULATIVE or ONE_OFF, this is set through the MalSimulatorSettings given to MalSimulator (`sim_settings`). Default is CUMULATIVE.

### CUMULATIVE reward

One off rewards means that the reward and agent receives for a specific step is calculated only based on all nodes performed so far in the simulation.

### ONE_OFF reward

One off rewards means that the reward and agent receives for a specific step is calculated only based on the nodes performed that step.

### Default behavior
- Attacker is rewarded for compromised nodes
- Defender is penalized for compromised nodes and enabled defenses

### Custom behavior
If a user wants to implement their own custom reward function, the current recommendation is to:

- Create a class that inherits MalSimulator
- Override methods:
  - `_attacker_step_reward`
  - `_defender_step_reward`

These methods are run to generate a reward every step for each agent (`MalSimAgentState`),
and they are defined like this:

```python
    def _attacker_step_reward(
        self,
        attacker_state: MalSimAttackerState,
        reward_mode: RewardMode,
    ) -> float:

    def _defender_step_reward(
        self,
        defender_state: MalSimDefenderState,
        reward_mode: RewardMode
    ) -> float:
```