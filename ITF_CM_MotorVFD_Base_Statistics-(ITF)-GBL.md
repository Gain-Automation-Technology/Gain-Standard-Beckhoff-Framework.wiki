
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# ITF_CM_MotorVFD_Base_Statistics (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/ITF_CM_MotorVFD_Base_Statistics.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/ITF_CM_MotorVFD_Base_Statistics.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD_Base_Statistics {
        <<interface>>
        +p_nCntStartFwd : ULINT
        +p_nCntStartRev : ULINT
        +p_nCntStop : ULINT
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD_Base_Statistics interfaceClass
```

## Properties

<details>
<summary><strong>p_nCntStartFwd</strong> : ULINT</summary>

```st
PROPERTY p_nCntStartFwd : ULINT
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_nCntStartRev</strong> : ULINT</summary>

```st
PROPERTY p_nCntStartRev : ULINT
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_nCntStop</strong> : ULINT</summary>

```st
PROPERTY p_nCntStop : ULINT
```

**Access:** Read/Write

</details>

