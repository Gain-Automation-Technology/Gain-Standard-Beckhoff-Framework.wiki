
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_MotorVFD_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_DUTs/ITF_CM_MotorVFD_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_DUTs/ITF_CM_MotorVFD_Base.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD_Base {
        <<interface>>
        +p_fActSpeed : LREAL
        +p_fReqSpeed : LREAL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD_Base:::interfaceClass
```

## Properties

<details>
<summary><strong>p_fActSpeed</strong> : LREAL</summary>

Actual speed

```st
PROPERTY p_fActSpeed : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fReqSpeed</strong> : LREAL</summary>

Set speed to drive

```st
PROPERTY p_fReqSpeed : LREAL
```

**Access:** Read/Write

</details>

