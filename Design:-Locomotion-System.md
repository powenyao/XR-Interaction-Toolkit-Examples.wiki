## Goals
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
  subgraph AM [Action Maps]
    LMA[Left Move Actions]
    LSA[Left Spin Actions]
    LTA[Left Teleport Actions]
    RMA[Right Move Actions]
    RSA[Right Spin Actions]
    RTA[Right Teleport Actions]
  end
  subgraph Locomotion Scheme Managers
    LSM[Left Scheme Manager]
    RSM[Right Scheme Manager]
  end
  CM --> LS
  NCM --> LS
  CT --> LS
  NCT --> LS
  LMA --> CM
  RMA --> CM
  LTA -. via interactor .-> NCM
  RTA -. via interactor .-> NCM
  LSA --> CT
  RSA --> CT
  LSA --> NCT
  RSA --> NCT
  LSM --> LMA
  LSM --> LTA
  LSM --> LSA
  RSM --> RMA
  RSM --> RTA
  RSM --> RSA
  linkStyle 4,6,8,10,12,13,14 stroke:#b5473e,color:black;
  linkStyle 5,7,9,11,15,16,17 stroke:#3e60b5,color:black;
  classDef leftNode fill:#f2c1bd,stroke:#b0b0b0;
  classDef rightNode fill:#bdcff2,stroke:#b0b0b0;
  classDef neutralNode fill:#dcdcde,stroke:#b0b0b0;
  class LMA,LTA,LSA,LSM leftNode;
  class RMA,RTA,RSA,RSM rightNode;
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

### Comparison to Unity's reference implementation

The original scheme manager works centrally for the XR rig, and enables/disables providers as a whole (in addition to input masking if applicable).

On the contrary, the proposed architecture "linearizes" the control flow, so that it cascades from scheme manager --> input actions --> locomotion providers.

#### Advantages
 - Provides cleaner abstractions to adjust each stage independently.
 - Maximum flexibility - can enable any subset of move/turn on any hand.
   - One may in fact enable both continuous and non-continuous simultaneously. This could be useful if the inputs are exclusive, e.g. axis to move, primary button to teleport. This may also be a user error, and the API user is expected to check [TBD].

### Future Work
As the provider as a whole is no longer disabled, it could waste some cycles running a "blank" `Update()` loop on every frame.