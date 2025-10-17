
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

# CM_MotionGroup_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/4_Control_Modules/CM_MotionGroup_Base/CM_MotionGroup_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/4_Control_Modules/CM_MotionGroup_Base/CM_MotionGroup_Base.TcPOU)


## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class CM_MotionGroup_Base {
        +m_GroupDisable()
        +m_GroupEnable()
        +m_GroupHalt()
        +m_GroupReset()
        +m_GroupStop()
        +m_Main()
        +m_UngroupAllAxes()
        +m_UpdateGroupState()
        +p_bStaAllAxesStanding
        +p_bStaEnable
        +p_bStaGroupDisabled
        +p_bStaGroupErrorStop
        +p_rstAxesGroupRef
        +p_rstConfig
    }

    class FB_CM_Base {
    }

    CM_MotionGroup_Base --|> FB_CM_Base : extends

    class ITF_CM_MotionGroup_Base {
        <<interface>>
    }

    CM_MotionGroup_Base ..|> ITF_CM_MotionGroup_Base : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| CM_MotionGroup_Base | m_GroupDisable | Method | Group disable |
| CM_MotionGroup_Base | m_GroupEnable | Method | Group enable |
| CM_MotionGroup_Base | m_GroupHalt | Method | Group halt |
| CM_MotionGroup_Base | m_GroupReset | Method | Reset possible alarms - NC reset  Uses the Beckhoff library function MC_Reset Returns current step of reset sequencer |
| CM_MotionGroup_Base | m_GroupStop | Method | Group stop |
| CM_MotionGroup_Base | m_Main | Method | Main method implementation |
| CM_MotionGroup_Base | m_UngroupAllAxes | Method | Ungroup all axes |
| CM_MotionGroup_Base | m_UpdateGroupState | Method | Set group state |
| CM_MotionGroup_Base | p_bStaAllAxesStanding | Property |  |
| CM_MotionGroup_Base | p_bStaEnable | Property |  |
| CM_MotionGroup_Base | p_bStaGroupDisabled | Property |  |
| CM_MotionGroup_Base | p_bStaGroupErrorStop | Property |  |
| CM_MotionGroup_Base | p_rstAxesGroupRef | Property |  |
| CM_MotionGroup_Base | p_rstConfig | Property |  |

## Relationships

### Inheritance/Extension

- Extends: `FB_CM_Base`
### Interfaces/Implements

- Implements: `ITF_CM_MotionGroup_Base`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` |[ST_CM_MotionGroup_Base_Config](ST_CM_MotionGroup_Base_Config-%28DUT%29-GBL_XTS)| `` | / Reference to configuration of ST_CM_MotionGroup_Base_Config |


## Methods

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

