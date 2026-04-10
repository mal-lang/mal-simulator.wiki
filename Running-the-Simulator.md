## Running a scenario simulation with the CLI

```
usage: malsim [-h] [-o OUTPUT_ATTACK_GRAPH] [-s SEED] [-t TTC_MODE] [-g] scenario_file

positional arguments:
  scenario_file         Can be found in https://github.com/mal-lang/malsim-scenarios/

options:
  -h, --help            show this help message and exit
  -o OUTPUT_ATTACK_GRAPH, --output-attack-graph OUTPUT_ATTACK_GRAPH
                        If set to a path, attack graph will be dumped there
  -s SEED, --seed SEED  If set to a seed, simulator will use it as setting
  -t TTC_MODE, --ttc-mode TTC_MODE
                        0: EFFORT_BASED_PER_STEP_SAMPLE
                        1: PER_STEP_SAMPLE
                        2: PRE_SAMPLE
                        3: EXPECTED_VALUE
                        4: DISABLED
  -g, --send-to-gui     If set, simulator will send actions to malsim-gui
  ```

This will create an attack graph using the configuration in the scenarios file, apply the rewards, register the agents and run the simulation.

## Running the simulator without the CLI

To run a more customized simulator you must write your own simulation loop. To use wrappers/gym envs, visit the [Envs page](https://github.com/mal-lang/mal-simulator/wiki/Envs)

To initialize the MalSimulator you either need a scenario file or an attack graph loaded through some other means.

### Initializing simulator programatically with a scenario file

The regular simulator works with attack graph nodes and keeps track on agents state with those.

```python
from malsim import MalSimulator, run_simulation, Scenario

logging.basicConfig() # Enable logging

SCENARIO_FILE = "tests/testdata/scenarios/traininglang_scenario.yml"
scenario = Scenario.load_from_file(SCENARIO_FILE)
sim = MalSimulator.from_scenario(scenario) # Can provide settings here
agent_actions = run_simulation(sim, scenario.agents)

```

## GUI, Visualization (slightly experimental)

![MAL GUI](https://github.com/mal-lang/mal-simulator/blob/main/docs/malgui.png)

It is possible to view simulation runs graphically with the tool **MALSIM GUI**. The recommended way to run it is through docker:

`docker run -p 8888:8888 mrkickling/malsim-gui:0.0.0`

When you run simulations in the simulator, set `send_to_api=True` in the Malsimulator init or use the `-g` flag when running the simulator from command line.

This will show the model and the performed actions in the web GUI at http://localhost:8888.

You might find step-by-step instructions about how to run the MALSIM GUI tool in this [Tutorial](https://github.com/mal-lang/mal-tutorials/blob/main/tutorials/tutorial4/malsim-gui-tutorial.md). In addition, you will find more detailed and technical information about the tool in the [MALSIM GUI repository](https://github.com/mal-lang/malsim-gui)
