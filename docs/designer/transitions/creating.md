# Creating a Transition

Transitions connect states and define the conditions under which the automaton moves from one state to another.

---

## Adding a transition

1. Click **New Transition** in the left sidebar. The configuration panel opens on the right, with empty fields.
2. In the **Metadata** section, choose the **Input State** (where the transition starts) and the **Output State** (where it arrives). The options are the states of the current automaton.

The transition appears on the canvas as soon as both states are set. From then on the panel saves every change by itself: there is no save button.

![New transition on canvas](../../images/designer/transitions/new_transition.png)
/// caption
Fig.1 - A new transition from waitingIdle to relocated, with its configuration panel
///

To give up before the transition appears, click **×** in the panel header. Nothing is added.

!!! note
    A transition can have the same state as both input and output. This creates a **self-loop**, drawn as a small loop on the state: the automaton remains in that state until a different condition is met.

---

## Configuring the transition

The panel has three sections:

| Section | Contents | See |
|---|---|---|
| **Metadata** | Input and output state; **Metric Value** and **Ignore Min Wait** (Transition) or **Target Min Wait** (TransitionNew) | [Metric Value and Clocks](metric_clocks.md) |
| **Clocks** | Clock constraints and clock resets | [Metric Value and Clocks](metric_clocks.md) |
| **Parameters** | **Target File**, **Target Automaton** and the variables passed to the child automaton | [Spawning Child Automata](transition_new.md) |

While the panel saves a change, **Applying changes…** appears at the top right of the canvas. To undo a change, press **Ctrl+Z**, also on a transition you have just created.

---

## The transition type

The panel title shows the type of the transition. On a new transition, the type follows the fields you fill in:

- **Transition**: the standard type.
- **TransitionNew**: you set a **Target File** and a **Target Automaton** in the Parameters section.
- **TransitionNewMulti**: you also set the loop variables.

While the panel of the new transition is open, the type changes with the fields, in both directions: if you empty the **Target Automaton**, a TransitionNew becomes a Transition again.

!!! warning "The type is fixed when you leave the panel"
    When you click elsewhere on the canvas or select another element, the type no longer changes. A saved Transition does not show the Parameters section, and a saved TransitionNew does not show the loop row. To change the type, delete the transition and create it again.

### Recommended order

1. Choose the **Input State** and the **Output State**.
2. If the transition must start a child automaton, set the **Target File** and the **Target Automaton** right away, and the loop row for a TransitionNewMulti. Check that the panel title shows the type you want.
3. Fill in the other fields of that type.
4. Click elsewhere: the type is fixed.

### Fields of each type

While you create a transition the panel shows every field, but only the fields of the final type are saved. A value set in a field of another type is lost, for example a Metric Value set before the Target, when the transition becomes a TransitionNew.

| Field | Transition | TransitionNew, TransitionNewMulti |
|---|---|---|
| **Metric Value** | ✓ | |
| **Ignore Min Wait** | ✓ | |
| **Target Min Wait** | | ✓ |
| **Target File**, **Target Automaton**, **Input Parameter** | | ✓ |
| **Clock Constraints**, **Clock Reset Variables** | ✓ | ✓ |

For a full description of each type and when to use it, see [Transition Types](types.md).

---

## Transitions on the canvas

Each transition is an arrow from the input state to the output state:

- the label shows the **Metric Value**;
- a transition that starts a child automaton shows **✚** and the name of the target automaton (**✚✚** for a TransitionNewMulti);
- a clock symbol marks a clock constraint, **↺** a clock reset. Hover the arrow to see them;
- two transitions in opposite directions between the same states are drawn as two separate arrows.

---

## Deleting a transition

Select a transition on the canvas by clicking its edge or label, click the **trash icon** in the top-right corner of the panel and confirm with **Delete**. To get it back, press **Ctrl+Z**.
