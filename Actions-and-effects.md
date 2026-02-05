# Actions and Effects in MAL

This page describes how **actions** and **effects** work in MAL and how they influence simulation behavior.

---

## Core Concepts

### Action
An **action** is an attack step that an agent can actively choose to perform during the simulation.

In MAL syntax, actions are typically defined with:

```
| action attemptSomething
```

Characteristics:

- Actions appear on the **attack surface**
- Agents can **select** them as part of their decision process
- They are subject to:
  - Traversability rules  
  - Viability rules  
  - Actionability rules  
  - TTC logic (if enabled)

In the example language:

```
| action attemptScan
| action attemptConnect
| action attemptAccess
| action attemptRead
```

These are the steps the attacker actually chooses during the tests.

---

### Effect
An **effect** is a step that is **automatically triggered** when its parent step is successfully compromised.

In MAL syntax:

```
& effect stepName
```

Characteristics:

- Effects are **not** part of the attack surface
- Agents **never choose** effects directly
- Effects execute **immediately and automatically** after a successful action (or another effect)
- Effects can recursively trigger more effects

Example:

```
| action attemptConnect
    -> connect

& effect connect
    -> attemptAccess
```

When `attemptConnect` succeeds:
1. `connect` is automatically performed (effect)
2. Its outgoing edges may unlock new actions (e.g. `attemptAccess`)

---

## Simulation Semantics

### What happens when an action succeeds

When an attacker successfully compromises an action node:

1. The action node is marked as **performed**
2. The simulator searches for all **reachable effect nodes** downstream
3. Each effect node that is:
   - Not already performed
   - Traversable under current state  
   is also marked as **performed**
4. This continues **recursively** along effect-only chains

Implementation entry point:
```
attacker_step_effects() → get_effects_of_attack_step()
```

Effects therefore behave like a **causal chain reaction** that follows only `causal_mode == "effect"` edges.

---

### Effects do NOT:

- Appear in the attack surface
- Require TTC rolls
- Count as agent decisions
- Get filtered by actionability rules

They are purely **state transitions caused by prior success**.

---

## Attack Surface vs Effects

`get_attack_surface()` explicitly excludes effect nodes:

```python
if child.causal_mode == 'effect':
    continue
```

This ensures:

| Step Type | Selectable by Agent | Appears in Attack Surface | Needs TTC | Auto-triggered |
|----------|---------------------|----------------------------|-----------|----------------|
| Action   | Yes                 | Yes                        | Yes       | No             |
| Effect   | No                  | No                         | No        | Yes            |

This is why tests show:

**Selected actions**
```
Net1:attemptScan
ComputerA:attemptConnect
...
```

**But recordings show**
```
Net1:attemptScan → Net1:scan
ComputerA:attemptConnect → ComputerA:connect
```

---

## Chains of Effects

Effects can trigger other effects:

```
& effect A -> B
& effect B -> C
```

If A triggers, the simulator performs:

```
A → B → C
```

Traversal stops when:
- A node was already performed, or
- A node is not traversable under current state

---

## What if `causal_mode = None`?

If a node’s edge has `causal_mode = None` (the default for normal step-to-step relations):

- It is treated as a **regular attack dependency**
- It behaves like a **normal prerequisite edge**
- It does **not** cause automatic execution

Meaning:

| Edge Type              | Behavior |
|------------------------|----------|
| `causal_mode = effect` | Child auto-executes when parent succeeds |
| `causal_mode = None`   | Child becomes available for future selection |

So a normal edge:

```
attemptConnect -> attemptAccess
```

means:
- `attemptAccess` becomes **reachable**
- But must still be **chosen** and **succeed** as its own action

---

## Do Entry Points Trigger Effects?

Yes.

When `compromise_entrypoints_at_start = True`, the simulator:

1. Marks all entry point nodes as **compromised**
2. Immediately applies **their effects recursively**

Code path:

```
initial_attacker_state()
  → get_entrypoint_compromises()
      → get_effects_of_attack_step()
```

So entry points behave exactly like **already-successful actions** at time 0.

This means:

- Entry points themselves are marked performed
- Any downstream effect chains are also performed
- This can unlock further actions before the first simulation step

---

## Mental Model

Think of MAL steps as two layers:

### Decision Layer (Actions)
What the attacker *chooses* to do.

### Consequence Layer (Effects)
What *automatically happens* in the system once something succeeds.

The simulator always executes:

```
Action success
    → Apply all cascading effects
        → Update system state
            → Recompute attack surface
```

Effects are therefore **state propagation mechanics**, not attacker behavior.

---

## Summary

- **Actions** are attacker-controlled steps.
- **Effects** are automatic consequences of successful steps.
- Effects never appear in the attack surface.
- Effects can chain recursively.
- Normal edges (`causal_mode = None`) are just prerequisites, not automatic triggers.
- Entry points trigger their full effect chains at simulation start (if enabled).
