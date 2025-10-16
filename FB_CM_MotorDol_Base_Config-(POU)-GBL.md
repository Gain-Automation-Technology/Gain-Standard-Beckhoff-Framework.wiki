# FB_CM_MotorDol_Base_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/_Config/FB_CM_MotorDol_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/_Config/FB_CM_MotorDol_Base_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorDol_Base_Config {
        +m_AddHmi(): BOOL
        +p_bCfgEnableReverse
        +p_tmCfgOutputStartDelay
        +p_tmCfgReversingDelay
    }

    class FB_CM_Base_Config {
    }

    FB_CM_MotorDol_Base_Config --|> FB_CM_Base_Config : extends

    class ITF_CM_MotorDol_Base_Config {
        <<interface>>
    }

    FB_CM_MotorDol_Base_Config ..|> ITF_CM_MotorDol_Base_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_MotorDol_Base_Config`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgEnableReverse` |`BOOL`| `` |  |
| `s_tmCfgOutputStartDelay` |`TIME`| `` |  |
| `s_tmCfgReversingDelay` |`TIME`| `` |  |
| `s_tmCfgStartDelay` |`TIME`| `` |  |


## Properties

<details>
<summary><strong>p_bCfgEnableReverse</strong></summary>

```st
PROPERTY p_bCfgEnableReverse
```

</details>

<details>
<summary><strong>p_tmCfgOutputStartDelay</strong></summary>

```st
PROPERTY p_tmCfgOutputStartDelay
```

</details>

<details>
<summary><strong>p_tmCfgReversingDelay</strong></summary>

```st
PROPERTY p_tmCfgReversingDelay
```

</details>

<details>
<summary><strong>p_tmCfgStartDelay</strong></summary>

```st
PROPERTY p_tmCfgStartDelay
```

</details>

