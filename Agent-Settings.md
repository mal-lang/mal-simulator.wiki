Attacker and defender agents are important for running simulations in the MAL Simulator.

## Attacker settings
type: "attacker"
entry_points: set of step names
goals: optional set of target steps
policy: name of agent class
config: passed to agent constructor
actionable_steps: NodePropertyRule
rewards: NodePropertyRule

## Defender settings

type: "defender"
policy
config
rewards
observable_steps
actionable_steps
false_positive_rates
false_negative_rates