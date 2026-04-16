## Scenarios

A scenario defines everything required to run a simulation:

- MAL language
- MAL model (inline or via file)
- Agent settings (attackers and defenders)
- Optional reward and node-property rules (observability, actionability, false-positive/negative rates)

Scenarios can be defined in YAML or built programmatically as malsim.scenario.Scenario objects.

### Scenario fields

Scenario files support only the fields listed below.

Required fields:
- lang_file
- one of: model_file or model
- one of: agent_settings or agents

Allowed fields:
- rewards
- observable_steps
- actionable_steps
- false_positive_rates
- false_negative_rates


### Scenario class structure

```python
class Scenario:

    def __init__(
        self,
        lang_file: str,
        model: Model | dict[str, Any] | str,
        agents: Iterable[AttackerSettings[str] | DefenderSettings],
        sim_settings: MalSimulatorSettings | None = BASE_SETTINGS,
    ):
        ...
```

### Example scenario file
```yml
extends: <path to another scenario>   # optional
lang_file: <path to .mar archive>
model_file: <path to model file>     # or use `model:` instead of `model_file`

agents:
  attacker1:
    type: attacker
    policy: BreadthFirstAttacker
    entry_points:
      - "Credentials:6:attemptCredentialsReuse"
    goals:
      - "Host A:fullAccess"
    config:
      seed: 1
    actionable_steps:
      by_asset_type:
        Host:
          - access
    ttc_overrides:
      by_asset_type:
        Host:
          access: HardAndCertain


  defender1:
    type: defender
    policy: DefendCompromisedDefender
    observable_steps:
      by_asset_name:
        User_3:
          - phishing

```

### Node property rule structure

All rule sections (rewards, observable_steps, actionable_steps, false_positive_rates, false_negative_rates) follow the same pattern:

```yml
rewards:
  by_asset_type:
    Host:
      access: 10
  by_asset_name:
    User_3:
      phishing: 5
```

Rules can specify either:
lists → treated as “True” for those nodes
dictionaries → mapping <step> → <value>

### Extending Scenarios

Instead of copy pasting an entire scenario file it is possible to extend the scenario and only override
specific values. Use the `extends` key pointing to another scenario. All keys present in the extending
scenario will override the settings in the original (extended) scenario when you load the extending scenario.

## Creation of Scenarios

### Programmatic creation

In the following snippet shows how to create an Scenario object programmatically. In this example, required to create a Scenario object are used. These are the __attack graph__ and the __agent settings__. To learn how to create these 2 objects, plese visit this [Tutorial](https://github.com/mal-lang/mal-tutorials/blob/main/tutorials/tutorial1/language-model-tutorial.md).

```python
from malsim import MalSimulator, Scenario

# 1. Create the Scenario object
# We only pass the mandatory components.
scenario = Scenario(
    attack_graph=attack_graph,
    agent_settings=agent_settings_list
)

# 2. Initialize the simulator from the scenario
simulator = MalSimulator.from_scenario(scenario)
```

### Creation via Graphic User Interface (GUI)

There is a second way to create an scenario: The mal-GUI tool allows you to laod a **malLang** or MAL Language and create a **model** graphically. The combination of these two elements will lead to the creation of a scenario. The following picture shows an example of a model created in this way:

<img width="830" height="480" alt="image-2" src="https://github.com/user-attachments/assets/568ba11f-4935-40b9-a694-f1ac5053b421" />

Once your scenario is finished, the tools allows you to export it and save as a file, as shown in the next picture:

<img width="830" height="480" alt="image" src="https://github.com/user-attachments/assets/7a732aeb-24b0-40cd-8dd5-04daf8d04811" />


You might find more information about this tool in [Repository](https://github.com/mal-lang/mal-gui). Also, to learn how to use the tool in detail, visit this [Tutorial](https://github.com/mal-lang/mal-tutorials/blob/main/tutorials/tutorial3/mal-gui-tutorial.md).

## Basic usage of Scenarios

### Loading Scenario

If you just want to load a scenario from a file, use `malsim.scenario.Scenario`.

```python
from malsim import Scenario

scenario = Scenario.load_from_file("scenario.yml")
```

### Creation of a Simulator from a scenario file

If you want to create a simulator from a scenario, use `MalSimulator.from_scenario`.

```python
from malsim import Scenario, MalSimulator

scenario = Scenario.load_from_file("scenario.yml")
mal_simulator = MalSimulator.from_scenario(scenario)
```
The returned MalSimulator contains the attackgraph created from the scenario, as well as registered agents or agent settings.
At this point, the simulator can be used for running a simulation.

(use or refer to function `malsim.mal_simulator.run_simulation` to create your own simulation loop).
`run_simulation` will return the paths each agent took during the simulation.

If you want deterministic simulations, give `sim_settings` with a seed to the MalSimulator,
and seed to agents in the scenario files.

```python
from malsim import (
    MalSimulator,
    MalSimulatorSettings,
    run_simulation,
    Scenario,
)

scenario = Scenario.load_from_file("scenario.yml")
sim = MalSimulator.from_scenario(
    scenario,
    sim_settings=MalSimulatorSettings(seed=10),
)

paths = run_simulation(sim, scenario.agent_settings)
```
