## Goals

Purpose of this feature is to allow flexible configuration of multiple locomotion abilities, while in-game. Particularly:
- Support continuous move, non-continuous move (teleport), continuous turn, non-continuous turn
- Handle any subset of locomotion abilities on either hand
- Allow runtime configuration of subsets, such as through wearable bands

## Architecture

```mermaid
%%{ init: { 'flowchart': { 'curve': 'monotoneX' } } }%%
flowchart LR
  LS[Locomotion System]
  subgraph Providers
    CM[Continuous Move Provider]
    NCM[Teleport Provider]
    CT[Continuous Turn Provider]
    NCT[Snap Turn Provider]
  end
  subgraph Action Maps
    LA_CM[Left Move Actions]
    LA_CT[Left Turn Actions]
    LA_NCM[Left Teleport Actions]
    LA_NCT[Left Snap Actions]
    RA_CM[Right Move Actions]
    RA_CT[Right Turn Actions]
    RA_NCM[Right Teleport Actions]
    RA_NCT[Right Snap Actions]
  end
  subgraph Locomotion Scheme Managers
    LSM[Left Scheme Manager]
    RSM[Right Scheme Manager]
  end
  CM --> LS
  NCM --> LS
  CT --> LS
  NCT --> LS
  LA_CM --> CM
  RA_CM --> CM
  LA_NCM -. via interactor .-> NCM
  RA_NCM -. via interactor .-> NCM
  LA_CT --> CT
  RA_CT --> CT
  LA_NCT --> NCT
  RA_NCT --> NCT
  LSM --> LA_CM
  LSM --> LA_NCM
  LSM --> LA_CT
  LSM --> LA_NCT
  RSM --> RA_CM
  RSM --> RA_NCM
  RSM --> RA_CT
  RSM --> RA_NCT
  linkStyle 4,6,8,10,12,13,14,15 stroke:#b5473e,color:black;
  linkStyle 5,7,9,11,16,17,18,19 stroke:#3e60b5,color:black;
  classDef leftNode fill:#f2c1bd,stroke:#b0b0b0;
  classDef rightNode fill:#bdcff2,stroke:#b0b0b0;
  classDef neutralNode fill:#dcdcde,stroke:#b0b0b0;
  class LA_CM,LA_NCM,LA_CT,LA_NCT leftNode;
  class RA_CM,RA_NCM,RA_CT,RA_NCT rightNode;
  class CM,NCM,CT,NCT,LS neutralNode;
```

## Code

### Built-in Components

The locomotion providers in the XR interaction toolkit already handle exclusive control of the XR origin, and blend left and right inputs if both are provided. These providers are used without any modification, and instead locomotion abilities are controlled by enabling/disabling input actions on each hand (see below).

### Customized Components

The action maps and scheme manager is modified with respect to [Unity's reference implementation](https://github.com/Unity-Technologies/XR-Interaction-Toolkit-Examples). This is to support rich subsets of locomotion abilities as desired. New set of schemes:
 - Continuous Move
 - Non-continuous Move
 - Continuous Turn
 - Non-continuous Turn

The scheme manager is duplicated on each hand and manages its respective input actions only. When a scheme is "turned on", it allows inputs to pass through to the respective locomotion provider.

Caveat: This also means that each action should now have a 1:1 mapping to a control scheme / provider. In other words, select only one per input binding:  
<img width="192" alt="image" src="https://user-images.githubusercontent.com/8874825/211232992-22d32780-9965-43bb-bb0a-2732621c81bc.png">

### Comparison to Unity's reference implementation

The original scheme manager works centrally for the XR rig, and enables/disables providers as a whole (in addition to input masking if applicable).

On the contrary, the proposed architecture "linearizes" the control flow, so that it cascades from scheme manager --> input actions --> locomotion providers. Advantages:
 - Provides cleaner abstractions to adjust each stage independently.
 - Maximum flexibility - can enable any subset of move/turn on any hand.
   - One may in fact enable both continuous and non-continuous simultaneously. This could be useful if the inputs are exclusive, e.g. axis to move, primary button to teleport. This may also be a user error, and the API user is expected to check [TBD].

## Caveats and Future Work
1. Ensure that ray interactor for teleport controller has "Select Action Trigger" set to "State". Without this, teleport will fail if the ray is moved between distinct teleportation areas.
2. Each action must be 1:1 mapped to a locomotion provider, even if the same control is used for multiple schemes.
   - For example, the same primary axis binding is used for both continuous and snap turn. However they must be defined independently with unique masks, and linked correspondingly to the turn providers.
   - To bypass this limitation, one approach could be to unassign/assign actions mapped to different providers, based on the control scheme. However this means the LSM would need to remember the original setting to restore it when needed.
3. As the provider as a whole is no longer disabled, it could waste some cycles running a "blank" `Update()` loop on every frame.
4. Input binding for teleport cancellation should use generic `Primary2DAxisClick` instead of controller-specific bindings like `joystickClicked` and `touchpadClicked`.