
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

# ITF_XTS_Environment (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Environment/DUTs/ITF_XTS_Environment.TcIO](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Environment/DUTs/ITF_XTS_Environment.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_XTS_Environment {
        <<interface>>
        +p_bEnvironmentReady : BOOL
        +p_bStaIsInitialized : BOOL
        +p_fStaTrackLenght : LREAL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_XTS_Environment interfaceClass
```

## Properties

<details>
<summary><strong>p_bEnvironmentReady</strong></summary>

```st
PROPERTY p_bEnvironmentReady : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaIsInitialized</strong></summary>

Returns the state of the initialization.

```st
PROPERTY p_bStaIsInitialized : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaTrackLenght</strong></summary>

```st
PROPERTY p_fStaTrackLenght : LREAL
```

**Access:** Read

</details>

