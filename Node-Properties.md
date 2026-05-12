## Node properties in the MAL Simulator

In order to use the MAL logic for attack simulations, a few additional "help" properties have been added to the attack graph nodes not defined in the MAL formalism per se.

### Blocked

An attack step node can be blocked by a defense if the defense is enabled and has the attack step node as a child.

- An OR node will only be blocked if all its parent nodes are blocking.
- An AND node will be blocked if any of its parent nodes are blocking.

### Necessity

We want to know whether an attacker needs to compromise an (`OR`/`AND`) attack step to progress (to its children). This concept is called necessity.

Why are not all nodes necessary?

**Answer**: To allow structures in the attack graph where steps are required in some but not all conditions.

**Example**: If you have encrypted data, you must first decrypt them in order to access them. However, if they’re not encrypted you can access the data directly, meaning that the decryption step is unnecessary

Attack steps:
  - An `OR`-step with all of parents necessary is necessary. If not all parents are necessary, the `OR`-node is unnecessary.
  - An `AND`-step with any parent necessary is necessary. If no parents are necessary the `AND`-node is unnecessary.

`defense` steps:
  - Enabled -> Necessary, Disabled -> Unnecessary

`exist` steps:
  - Necessary if it has none of its requirements met, otherwise unnecessary.

`notExist` steps:
  - Necessary if it has any of its requirements met, otherwise unnecessary.

Note: You can decide to ignore these rules effect on attack surfaces with settings:

- `attack_surface_skip_unnecessary`

### Compromised

A node becomes compromised by an attacker if:
1. The node is set as an entrypoint for the attacker.
2. The node is traversable for an attacker and the attacker decides to compromise it.

If TTCs are enabled, the compromise might require several attempts.

### Traversability

[Implementation](https://github.com/mal-lang/mal-simulator/blob/0144efd78d78b606ab25c74a73675e00dafd4887/malsim/mal_simulator.py#L417)

Traversability is a per-attacker node property. Based on an attackers previously compromised nodes, an additional node is traversable iff:
1. The node is viable
2. If node is type OR, at least one of its parents must be reached
3. If node is type AND, all of its necessary parents must be reached

If these are not true, the node is not traversable.

### Actionability / Observability

Actionability/observability are two additional options a node can have, and can be set in a scenario.

They do not affect viability or necessity, but act as a filter.

Observability means that a node is observed by a defender when it is compromised. Being observed in this case means it is added to the `MalSimDefenderState.observed_nodes`.

Actionability currently has no impact in the base simulator, but is used in Vejde MALSIM it controls whether a certain type of attack step can be used as an action by agents or not.
