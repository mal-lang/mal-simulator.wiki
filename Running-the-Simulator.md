# Running the Simulator

This page describes the different ways to run simulations using MAL Simulator. Most users will start with the command-line interface (CLI), while advanced users may choose to interact with the simulator programmatically through Python.

## Overview

A simulation represents the execution of a scenario involving one or more attackers and defenders operating on an attack graph.

When a scenario is executed, the simulator typically performs the following steps:

1. Loads the scenario configuration.
2. Generates or loads an attack graph.
3. Applies reward definitions.
4. Creates and initializes agents.
5. Initializes the simulator state.
6. Executes the simulation until a termination condition is reached.

The scenario file determines how the simulation is configured, including which model is used, how the attack graph is generated, which agents participate, and how rewards are assigned.

For details about scenario configuration, see the Scenario documentation.

---

## Running a Simulation with the CLI

The simplest way to run a simulation is through the command-line interface.

```text
usage: malsim [-h] [-o OUTPUT_ATTACK_GRAPH] [-s SEED] [-t TTC_MODE] [-g] scenario_file

positional arguments:
  scenario_file

options:
  -h, --help
  -o OUTPUT_ATTACK_GRAPH, --output-attack-graph OUTPUT_ATTACK_GRAPH
  -s SEED, --seed SEED
  -t TTC_MODE, --ttc-mode TTC_MODE
  -g, --send-to-gui
```

### Parameters

#### scenario_file

Path to a scenario configuration file.

The scenario file describes the simulation setup, including:

* The model to use.
* Attack graph generation configuration.
* Agent definitions.
* Reward configuration.
* Simulator settings.

Example scenario files can be found in:

https://github.com/mal-lang/malsim-scenarios

#### --output-attack-graph

Exports the generated attack graph to a file before the simulation starts.

This can be useful when:

* Debugging scenario configurations.
* Inspecting generated attack graphs.
* Reusing attack graphs in external tools.

#### --seed

Sets the random seed used by the simulator.

Providing the same seed makes stochastic simulations reproducible and helps when debugging or comparing results across runs.

#### --ttc-mode

Controls how Time-To-Compromise (TTC) values are evaluated during simulation.

Different TTC modes provide different trade-offs between realism, reproducibility, and computational cost.

See the TTC documentation for a detailed explanation of each mode.

#### --send-to-gui

Streams simulation events to the MALSIM GUI.

This allows simulation progress, attack graph state, and agent actions to be visualized in real time.

See the GUI documentation for setup and usage instructions.

### Example

```bash
malsim scenarios/example.yml
```

Run a simulation using a scenario file.

```bash
malsim --seed 1234 scenarios/example.yml
```

Run a reproducible simulation using a fixed random seed.

```bash
malsim --output-attack-graph graph.json scenarios/example.yml
```

Export the generated attack graph before running the simulation.

---

## Running the Simulator Programmatically

The command-line interface is suitable for executing complete simulations from predefined scenario files.

For more advanced use cases, you can interact directly with the simulator through Python.

Common reasons include:

* Implementing custom simulation loops.
* Training reinforcement learning agents.
* Collecting custom metrics.
* Running large experiment batches.
* Integrating the simulator into research pipelines.
* Using environment abstractions compatible with external RL frameworks.

### Initializing from a Scenario File

```python
import logging

from malsim import MalSimulator, Scenario, run_simulation

logging.basicConfig()

SCENARIO_FILE = "tests/testdata/scenarios/traininglang_scenario.yml"

scenario = Scenario.load_from_file(SCENARIO_FILE)

sim = MalSimulator.from_scenario(scenario)

agent_actions = run_simulation(
    sim,
    scenario.agents
)
```

This example:

1. Loads a scenario file.
2. Creates a simulator instance.
3. Registers the configured agents.
4. Executes a complete simulation.
5. Returns the actions performed by the agents.

### Custom Simulation Loops

Instead of using `run_simulation`, you can interact with the simulator directly and implement your own execution loop.

This provides complete control over:

* Action selection.
* Observation handling.
* Termination conditions.
* Reward collection.
* Logging and metrics.

This approach is commonly used for experimentation, research, and reinforcement learning.

---

## Environments and Reinforcement Learning

The simulator provides environment abstractions ("envs") designed for reinforcement learning and interactive simulation.

An environment exposes the simulator through a standardized interface where an external agent repeatedly:

1. Observes the current state.
2. Selects an action.
3. Receives a reward.
4. Advances the simulation.

This pattern is widely used by reinforcement learning libraries and training frameworks.

Additional wrappers can be used to modify or extend environment behavior, such as:

* Observation transformations.
* Action-space adaptations.
* Reward shaping.
* Additional logging or instrumentation.

For details, see the Envs documentation.

---

## Vectorized Environments

Vectorized environments allow multiple independent simulator instances to run in parallel through a single interface.

The primary goal is to improve throughput when large numbers of simulation episodes must be executed.

Typical use cases include:

* Reinforcement learning training.
* Hyperparameter optimization.
* Benchmarking.
* Large-scale experimentation.

Benefits include:

* Improved CPU utilization.
* Faster experience collection.
* Efficient batch execution.
* Compatibility with RL frameworks that support vectorized environments.

See the Vectorized Environment documentation for implementation details and usage examples.

---

## Visualization

Simulation runs can be visualized using MALSIM GUI.

The GUI provides:

* Model visualization.
* Agent action tracking.
* Simulation playback.
* Real-time monitoring of simulation progress.

![MAL GUI](https://github.com/mal-lang/mal-simulator/blob/main/docs/malgui.png) It is possible to view simulation runs graphically with the tool **MALSIM GUI**. The recommended way to run it is through docker: docker run -p 8888:8888 mrkickling/malsim-gui:0.0.0 When you run simulations in the simulator, set send_to_api=True in the Malsimulator init or use the -g flag when running the simulator from command line. This will show the model and the performed actions in the web GUI at http://localhost:8888. You might find step-by-step instructions about how to run the MALSIM GUI tool in this [Tutorial](https://github.com/mal-lang/mal-tutorials/blob/main/tutorials/tutorial4/malsim-gui-tutorial.md). In addition, you will find more detailed and technical information about the tool in the [MALSIM GUI repository](https://github.com/mal-lang/malsim-gui)
