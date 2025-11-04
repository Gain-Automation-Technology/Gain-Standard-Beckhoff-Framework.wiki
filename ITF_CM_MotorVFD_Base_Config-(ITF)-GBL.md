
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# ITF_CM_MotorVFD_Base_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/ITF_CM_MotorVFD_Base_Config.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/ITF_CM_MotorVFD_Base_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD_Base_Config {
        <<interface>>
        +p_bCfgAlwReverse : BOOL
        +p_bCfgInvertRotation : BOOL
        +p_fCfgJogSpeed_Fast : LREAL
        +p_fCfgJogSpeed_Slow : LREAL
        +p_fCfgVelocityWindowSize : LREAL
        +p_rstCfgAlmInvalidVelocity : REFERENCE TO ST_AlarmHandler_Config
        +p_rstCfgAlmReverseNotAllowed : REFERENCE TO ST_AlarmHandler_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD_Base_Config interfaceClass
```

## Properties

<details>
<summary><strong>p_bCfgAlwReverse</strong> : BOOL</summary>

```st
PROPERTY p_bCfgAlwReverse : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_bCfgInvertRotation</strong> : BOOL</summary>

```st
PROPERTY p_bCfgInvertRotation : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fCfgJogSpeed_Fast</strong> : LREAL</summary>

```st
PROPERTY p_fCfgJogSpeed_Fast : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fCfgJogSpeed_Slow</strong> : LREAL</summary>

```st
PROPERTY p_fCfgJogSpeed_Slow : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fCfgVelocityWindowSize</strong> : LREAL</summary>

```st
PROPERTY p_fCfgVelocityWindowSize : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_rstCfgAlmInvalidVelocity</strong> : REFERENCE TO ST_AlarmHandler_Config</summary>

```st
PROPERTY p_rstCfgAlmInvalidVelocity : REFERENCE TO ST_AlarmHandler_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstCfgAlmReverseNotAllowed</strong> : REFERENCE TO ST_AlarmHandler_Config</summary>

```st
PROPERTY p_rstCfgAlmReverseNotAllowed : REFERENCE TO ST_AlarmHandler_Config
```

**Access:** Read

</details>

