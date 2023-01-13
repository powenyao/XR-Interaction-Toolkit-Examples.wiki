## Goals
Purpose of the controller manager is to ensure that the right XR controllers and input bindings are enabled based on whether the user is "idle", "teleporting", or "interacting" with an object. For instance:
 - Disable ability to grab when performing a teleportation
 - Disable other interactors when one is grabbing an object (i.e. between direct and ray)

## Architecture

States (adapted from [Unity's reference implementation](https://github.com/Unity-Technologies/XR-Interaction-Toolkit-Examples)):
 - Select: The user is "idle", i.e. interactors are enabled and waiting for some action
 - Teleport: User has entered teleportation mode and actively pointing towards a destination
 - Interact: User is actively grabbing an object, and may translate/rotate it while in hand (anchor adjustment)

```mermaid
stateDiagram-v2
  direction LR
  Select --> Teleport : Activate
  Teleport --> Select : Complete
  Select --> Interact : Grab
  Interact --> Select : Drop
```

For our purposes, we would also like the user to perform locomotion while holding an object. As anchor adjustment typically uses the same controls as locomotion, the design will need to disable anchors while in Interact state. The new state machine would be:

```mermaid
stateDiagram-v2
  direction LR
  Select --> Teleport : Activate
  Teleport --> Select : Complete
  Select --> Interact : Grab
  Interact --> Select : Drop
  Interact --> Teleport+Interact : Activate
  Teleport+Interact --> Interact : Complete
  Teleport+Interact --> Teleport : Drop
```

## Design Decisions

 - Currently only the second state machine is supported, as that is the main use-case.
 - As each hand can have its own locomotion abilities, the controller manager is defined independently for both left and right.
 - Each hand has two types of "selectors": direct and ray. Ideally, both these selectors should be disabled when either one grabs an object (thereby exiting the select state).
   - However, as long as the ray interactor is configured into the state machine, there is no functional/cosmetic concern as the direct interactor does not have a ray component.

## Future Work

There is a placeholder flag to switch to the first state machine, but is unimplemented.