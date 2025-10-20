
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

# FB_XTS_Environment (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Environment/FB_XTS_Environment.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Environment/FB_XTS_Environment.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_XTS_Environment {
        +m_DetectAllPositionsMovers()
        +m_Main()
        +m_MoverIdDetection()
        +m_Utilities()
        +p_bEnvironmentReady
        +p_bStaIsInitialized
        +p_fStaTrackLenght
        +p_itfSourceInfo
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector_Connector
        +i_stConfig : ST_FB_XTS_Environment_Config
        +q_stStaAlarms_CollectedAction : ST_AlarmCollector_ActionStates
    }

    class FB_Base {
    }

    FB_XTS_Environment --|> FB_Base : extends
```

## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_XTS_Environment | m_DetectAllPositionsMovers | Method | When not all movers valid trigger redetection do search all movers again |
| FB_XTS_Environment | m_Main | Method | Main method of the FB |
| FB_XTS_Environment | m_MoverIdDetection | Method | Mover id detection |
| FB_XTS_Environment | m_Utilities | Method | Utilities |
| FB_XTS_Environment | p_bEnvironmentReady | Property |  |
| FB_XTS_Environment | p_bStaIsInitialized | Property |  |
| FB_XTS_Environment | p_fStaTrackLenght | Property |  |
| FB_XTS_Environment | p_itfSourceInfo | Property |  |

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` |`BOOL`| `FALSE` | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` |`BOOL`| `` | Request reset of all alarms. |
| `i_itfAlarmCollector_Parent` |`ITF_AlarmCollector_Connector`| `` | Interface of the parent alarm collector |
| `i_stConfig` |[ST_FB_XTS_Environment_Config](ST_FB_XTS_Environment_Config-%28DUT%29-GBL_XTS)| `` | Reference to configuration/settings of CM_Encoder |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stStaAlarms_CollectedAction` |`ST_AlarmCollector_ActionStates`| `` | Collected state of alarm handlers and child alarm collectors |


## Methods

<details>
<summary><strong>m_DetectAllPositionsMovers</strong> → BOOL</summary>

When not all movers valid trigger redetection do search all movers again

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

<details>
<summary><strong>m_MoverIdDetection</strong> → BOOL</summary>

Mover id detection

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_Utilities</strong></summary>

Utilities

</details>

