# CM_MotionGroup_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/4_Control_Modules/CM_MotionGroup_Base/CM_MotionGroup_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/4_Control_Modules/CM_MotionGroup_Base/CM_MotionGroup_Base.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_MotionGroup_Base {
        +i_rstConfig: REFERENCE TO ST_CM_MotionGroup_Base_Config
        -IQ_AxisGroup: AXES_GROUP_REF
        +m_GroupDisable() BOOL
        +m_GroupEnable() BOOL
        +m_GroupHalt() BOOL
        +m_GroupReset()
        +m_GroupStop() BOOL
        +m_Main()
        +m_UngroupAllAxes() BOOL
        +m_UpdateGroupState()
        +m_AddHmi(): BOOL
        +p_bStaAllAxesStanding
        +p_bStaEnable
        +p_bStaGroupDisabled
    }

    class FB_CM_Base {
    }

    CM_MotionGroup_Base --|> FB_CM_Base : extends

    class ITF_CM_MotionGroup_Base {
        <<interface>>
    }

    CM_MotionGroup_Base ..|> ITF_CM_MotionGroup_Base : implements
```

## Relationships

### Inheritance/Extension

- Extends: `FB_CM_Base`
### Interfaces/Implements

- Implements: `ITF_CM_MotionGroup_Base`

## 🔗 Related Components

This component uses the following components:

- `FB_AlarmHandler`
- `MC_GroupDisable`
- `MC_GroupEnable`
- `MC_GroupHalt`
- `MC_GroupReadError`
- `MC_GroupReadStatus`
- `MC_GroupReset`
- `MC_GroupStop`
- `MC_UngroupAllAxes`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_rstConfig` |`REFERENCE TO ST_CM_MotionGroup_Base_Config`| `` | / Reference to configuration of ST_CM_MotionGroup_Base_Config |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `IQ_AxisGroup` |`AXES_GROUP_REF`| `` |  |
| `s_fbGroupStop` |`MC_GroupStop`| `` |  |
| `s_fbGroupHalt` |`MC_GroupHalt`| `` |  |
| `s_fbGroupEnable` |`MC_GroupEnable`| `` |  |
| `s_fbGroupDisable` |`MC_GroupDisable`| `` |  |
| `s_fbGroupReset` |`MC_GroupReset`| `` |  |
| `s_fbGroupReadStatus` |`MC_GroupReadStatus`| `` |  |
| `s_fbGroupReadError` |`MC_GroupReadError`| `` |  |
| `s_fbUngroupAllAxes` |`MC_UngroupAllAxes`| `` |  |
| `s_fbAlmGroupCommand` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmGroupError` |`FB_AlarmHandler`| `` |  |


## Methods

<details>
<summary><strong>_m_Alarms</strong></summary>

Handle alarms

</details>

<details>
<summary><strong>_m_CallMCFunctions</strong></summary>

Call mc functions

</details>

<details>
<summary><strong>m_GroupDisable</strong> → BOOL</summary>

Group disable

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_GroupEnable</strong> → BOOL</summary>

Group enable

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_GroupHalt</strong> → BOOL</summary>

Group halt

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_GroupReset</strong></summary>

Reset possible alarms - NC reset 
Uses the Beckhoff library function MC_Reset
Returns current step of reset sequencer

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_GroupStop</strong> → BOOL</summary>

Group stop

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method implementation

</details>

<details>
<summary><strong>m_UngroupAllAxes</strong> → BOOL</summary>

Ungroup all axes

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_UpdateGroupState</strong></summary>

Set group state

</details>

## Properties

<details>
<summary><strong>p_bStaAllAxesStanding</strong></summary>

```st
PROPERTY p_bStaAllAxesStanding : BOOL
```

</details>

<details>
<summary><strong>p_bStaEnable</strong></summary>

```st
PROPERTY p_bStaEnable : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_bStaGroupDisabled</strong></summary>

```st
PROPERTY p_bStaGroupDisabled : BOOL
```

</details>

<details>
<summary><strong>p_bStaGroupErrorStop</strong></summary>

```st
PROPERTY p_bStaGroupErrorStop : BOOL
```

</details>

<details>
<summary><strong>p_rstAxesGroupRef</strong></summary>

```st
PROPERTY p_rstAxesGroupRef : REFERENCE TO AXES_GROUP_REF
```

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

```st
PROPERTY p_rstConfig
```

</details>

