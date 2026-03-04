Attacker and defender agents perform actions in the MAL Simulator.

## Registering agents

### In Scenario file

Agent settings can be defined in a [Scenario file](https://github.com/mal-lang/mal-simulator/wiki/Scenarios). This will automatically register the agents in the simulator when initializing a MalSimulator with `MalSimulator.from_scenario(...)` or through the cli `malsim`.

### In MalSimulator initialization

When initializing a MalSimulator object, agent settings can be given as an argument:

```python
    from malsim.config.agent_settings import AttackerSettings, DefenderSettings
    from malsim.policies.random_agent import RandomAgent

    agent_settings: AgentSettings = {
        'Attacker1': AttackerSettings(
            name='Attacker1', entry_points=entry_points, goals=goals, policy=RandomAgent
        ),
        'Defender1': DefenderSettings(name='Defender1', policy=RandomAgent),
    }
    attack_graph = AttackGraph(corelang_lang_graph, model)
    sim = MalSimulator(attack_graph, agent_settings=agent_settings)
```

### With MalSimulator methods

After the simulator is initialized, it is possible to register agents one by one using `MalSimulator.register_defender` or `MalSimulator.register_attacker`:

```python
    sim = MalSimulator(attack_graph)
    sim.register_attacker(attacker_name, entry_points)
    sim.register_defender(defender_name)
```

For registering custom agent settings, use `MalSimulator.register_attacker_settings` and `MalSimulator.register_defender_settings`.

## Attacker settings
```
class AttackerSettings(AgentRuntimeMixin):
    """Settings for an attacker in a scenario."""
    name: str
    entry_points: set[str] | set[AttackGraphNode]
    goals: set[str] | set[AttackGraphNode] = field(default_factory=set)
    policy: Optional[type] = None
    actionable_steps: Optional[NodePropertyRule] = None
    rewards: Optional[NodePropertyRule] = None
    ttc_overrides: Optional[NodePropertyRule] = None
    config: dict[str, Any] = field(default_factory=dict)
    type: AgentType = AgentType.ATTACKER
```

Attacker Settings are what is used to register an attacker in the simulator.
The attacker needs a name and entry points.

### Entry points

Tells the simulator where the attacker agent 'starts off'

### Goals

Tells the simulator that the agent is terminated once it has compromised the nodes in `goals`.

### Policy

Tells the `run_simulation` function which policy (policies can be found in [malsim.policies](https://github.com/mal-lang/mal-simulator/tree/main/malsim/policies)) should be used for the agent (optional) when running the simulation loop.



### actionable_steps

Tells the simulator which steps can be added to the attacker action surface (optional - all steps are actionable if no actionability is set).
This feature is not commonly used for attackers, but more useful for defenders.

### rewards

Tells the simulator what reward the agent gets for compromising a step.

### ttc_overrides

Overrides TTC distributions from the language for specific steps for this agent.

### config

The config object is given to 'get_next_action' when running the agents policy class.

### type

Always AgentType.ATTACKER

## Defender settings

class DefenderSettings(AgentRuntimeMixin):
    """Settings for a defender in a scenario."""

    name: str
    policy: Optional[type] = None
    observable_steps: Optional[NodePropertyRule] = None
    actionable_steps: Optional[NodePropertyRule] = None
    rewards: Optional[NodePropertyRule] = None
    false_positive_rates: Optional[NodePropertyRule] = None
    false_negative_rates: Optional[NodePropertyRule] = None
    config: dict[str, Any] = field(default_factory=dict)
    type: AgentType = AgentType.DEFENDER


Defender settings are used to register a defender agent in the simulator.

### Name

Unique identifier for the defender agent within the scenario.

### Policy

Specifies which policy class is used by run_simulation to control the defender’s behavior. Policies for defenders are found in `malsim.policies`.

### Observable steps

Defines which attack graph steps the defender can observe. This controls the defender’s visibility into attacker activity.

If not set, the defender is assumed to observe all relevant steps. When set, only steps matching this rule produce signals available to the defender’s policy.

This directly limits the defender’s situational awareness.

### Actionable steps

Defines which steps the defender is allowed to act upon. These corresponds to defense steps.

If not set, all defender-capable steps are considered actionable. When set, the defender’s action surface is restricted to matching steps only.

### Rewards

Specifies the reward structure for the defender. Rewards for defenders are used as penalties.

### False positive rates

Defines the probability that the defender incorrectly believes a step has been attacked or compromised when it has not.

### False negative rates

Defines the probability that the defender fails to observe a real attacker action on a step that is otherwise observable.

### Config

Arbitrary configuration dictionary passed to the defender policy’s get_next_action method during simulation. Used for policy-specific parameters, internal thresholds, or model settings.

### Type

Always set to AgentType.DEFENDER.

## Agent States

AgentStates (MalSimAttackerState / MalSimDefenderState) are used to store agents current state.

### MalSimAttackerState (malsim.mal_simulator.attacker_state)

```python
class MalSimAttackerState(MalSimAgentState):
    """Stores the state of an attacker in the simulator"""

    entry_points: frozenset[AttackGraphNode]
    num_attempts: MappingProxyType[AttackGraphNode, int]
    step_attempted_nodes: frozenset[AttackGraphNode]
    goals: frozenset[AttackGraphNode] = field(default_factory=frozenset)
    ttc_overrides: MappingProxyType[AttackGraphNode, TTCDist] = field(
        default_factory=lambda: MappingProxyType({})
    )
    ttc_value_overrides: MappingProxyType[AttackGraphNode, float] = field(
        default_factory=lambda: MappingProxyType({})
    )
    impossible_step_overrides: frozenset[AttackGraphNode] = field(
        default_factory=frozenset
    )
    reward_rule: Optional[NodePropertyRule] = None
    actionability_rule: Optional[NodePropertyRule] = None
```

### MalSimDefenderState  (malsim.mal_simulator.defender_state)

```python
class MalSimDefenderState(MalSimAgentState):
    """Stores the state of a defender in the simulator"""

    compromised_nodes: frozenset[AttackGraphNode]
    step_compromised_nodes: frozenset[AttackGraphNode]
    observed_nodes: frozenset[AttackGraphNode]
    step_observed_nodes: frozenset[AttackGraphNode]
    logs: tuple[LogEntry, ...] = field(default_factory=tuple)
    reward_rule: Optional[NodePropertyRule] = None
    actionability_rule: Optional[NodePropertyRule] = None
    false_positive_rates_rule: Optional[NodePropertyRule] = None
    false_negative_rates_rule: Optional[NodePropertyRule] = None
    observability_rule: Optional[NodePropertyRule] = None
```

The latest agent states are returned from `MalSimulator.step(...)` and stored in MalSimulator.agent_states for later access. 