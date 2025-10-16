# FB_CM_MotorVFD_Base_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/FB_CM_MotorVFD_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/FB_CM_MotorVFD_Base_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorVFD_Base_Config {
        +m_AddHmi(): BOOL
        +p_bCfgAlwReverse
        +p_bCfgInvertRotation
        +p_fCfgJogSpeed_Fast
    }

    class FB_CM_Base_Config {
    }

    FB_CM_MotorVFD_Base_Config --|> FB_CM_Base_Config : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —


## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgAlwReverse` |`BOOL`| `TRUE` |  |
| `s_bCfgInvertRotation` |`BOOL`| `FALSE` |  |
| `s_fCfgJogSpeed_Fast` |`LREAL`| `` |  |
| `s_fCfgJogSpeed_Slow` |`LREAL`| `` |  |
| `s_fCfgVelocityWindowSize` |`LREAL`| `` |  |
| `s_stCfgAlmInvalidVelocity` |`ST_AlarmHandler_Config`| `` |  |
| `s_stCfgAlmReverseNotAllowed` |`ST_AlarmHandler_Config`| `` |  |


## Properties

<details>
<summary><strong>p_bCfgAlwReverse</strong></summary>

```st
PROPERTY p_bCfgAlwReverse : BOOL
```

</details>

<details>
<summary><strong>p_bCfgInvertRotation</strong></summary>

```st
PROPERTY p_bCfgInvertRotation : BOOL
```

</details>

<details>
<summary><strong>p_fCfgJogSpeed_Fast</strong></summary>

```st
PROPERTY p_fCfgJogSpeed_Fast : LREAL
```

</details>

<details>
<summary><strong>p_fCfgJogSpeed_Slow</strong></summary>

```st
PROPERTY p_fCfgJogSpeed_Slow : LREAL
```

</details>

<details>
<summary><strong>p_fCfgVelocityWindowSize</strong></summary>

```st
PROPERTY p_fCfgVelocityWindowSize : LREAL
```

</details>

<details>
<summary><strong>p_rstCfgAlmInvalidVelocity</strong></summary>

```st
PROPERTY p_rstCfgAlmInvalidVelocity : REFERENCE TO ST_AlarmHandler_Config
```

</details>

<details>
<summary><strong>p_rstCfgAlmReverseNotAllowed</strong></summary>

```st
PROPERTY p_rstCfgAlmReverseNotAllowed : REFERENCE TO ST_AlarmHandler_Config
```

</details>

