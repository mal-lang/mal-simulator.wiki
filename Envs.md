# ENVS (TO‐DO)

**Warning!** The current page is under construction. The displayed information might not be up-to-date.

In the MAL Ecosystem you have the possibility to use **Envs** or Environments, which can be described as wrappers too, in order to generate observations. These observations can be used in 'Machine Learning'-related tasks.

## Graphical Gym Interface

The Graphical Gym Interface provides a graph-structured observation and action space for the MAL simulator, designed for use with graph neural networks and other graph-based reinforcement learning algorithms.

<br>
<img width="412" height="261" alt="GraphicalGymInterface" src="https://github.com/user-attachments/assets/7b2b1474-c2d7-4509-9bb5-21a69aa856cb" />


The interface represents the attack graph as a structured observation with nodes (assets, steps, associations, logic gates) and edges (relationships between nodes). This graph structure is encoded using Coordinate (COO) format for efficient representation and processing.

You might find more information about this tool [Here](https://github.com/mal-lang/mal-simulator/blob/main/malsim/envs/graph/README.md)

## Legacy

The information displayed on this page corresponds to legacy tools within the MAL Simulator tools. 

### Running the Gym envs

You can run the gym envs.

```python
import logging

import gymnasium as gym
from gymnasium.spaces import MultiDiscrete, Dict

from malsim.envs.gym_envs import register_envs

# Enable logging to stdout
logging.basicConfig()

env_name = "MALDefenderEnv"
scenario_file = "tests/testdata/scenarios/traininglang_scenario.yml"
register_envs()
env: gym.Env[Dict, MultiDiscrete] = gym.make(
    env_name,
    scenario_file=scenario_file
)

# info contains serialized action mask
obs, info = env.reset()

# Simulation loop
term = False
while not term:
    # Sample an action from action space
    serialized_action = env.action_space.sample(info['action_mask'])
    obs, rew, term, trunc, info = env.step(serialized_action)
```


### Running the VectorizedEnv (serialized observations)

You can run the vectorizedEnvs without gymnasium to receive serialized observations.

```python

import logging
from typing import Optional

from malsim import Scenario, MalSimulator
from malsim.envs import MalSimVectorizedObsEnv

logging.basicConfig() # Enable logging

scenario_file = "tests/testdata/scenarios/traininglang_scenario.yml"
scenario = Scenario.load_from_file(scenario_file)

# The vectorized obs env is a wrapper that creates serialized observations
# for the simulator, similar to how the old simulator used to work, tailored
# for use in gym envs.
vectorized_env = MalSimVectorizedObsEnv(MalSimulator.from_scenario(scenario))

# Run reset after agents are registered
obs, info = vectorized_env.reset()

# You need to write your own simulator loop:
while not vectorized_env.sim.done():
    actions: dict[str, tuple[int, Optional[int]]] = {}

    for agent in scenario.agents:
        vectorized_agent_info = info[agent['name']] # Contains action mask which can be used
        regular_agent_info = vectorized_env.sim.agent_states[agent['name']] # Also contains action mask
        action = next(iter(regular_agent_info.action_surface))

        if action:
            actions[agent['name']] = (1, vectorized_env.node_to_index(action))
        else:
            actions[agent['name']] = (0, None)

    obs, rew, term, trunc, info = vectorized_env.step(actions)


```