# FB_XTS_Environment (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Environment/FB_XTS_Environment.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Environment/FB_XTS_Environment.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_XTS_Environment {
        +i_bReqEnable: BOOL = FALSE
        +i_bReqReset: BOOL
        +i_itfAlarmCollector_Parent: ITF_AlarmCollector_Connector
        +i_rstConfig: REFERENCE TO ST_FB_XTS_Environment_Config
        +q_stStaAlarms_CollectedAction: ST_AlarmCollector_ActionStates
        +m_DetectAllPositionsMovers() BOOL
        +m_Main()
        +m_MoverIdDetection() BOOL
        +m_Utilities()
        +m_AddHmi(): BOOL
        +p_bEnvironmentReady
        +p_bStaIsInitialized
        +p_fStaTrackLenght
    }

    class FB_Base {
    }

    FB_XTS_Environment --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
### Interfaces/Implements

- Implements: —


## 🔗 Related Components

This component uses the following components:

- `FB_AlarmCollector`
- `FB_AlarmHandler`
- `FB_TcIoXtsEnvironment`
- `ITF_AlarmCollector_Connector`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` |`BOOL`| `FALSE` | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` |`BOOL`| `` | Request reset of all alarms. |
| `i_itfAlarmCollector_Parent` |`ITF_AlarmCollector_Connector`| `` | Interface of the parent alarm collector |
| `i_rstConfig` |`REFERENCE TO ST_FB_XTS_Environment_Config`| `` | Reference to configuration/settings of CM_Encoder |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stStaAlarms_CollectedAction` |`ST_AlarmCollector_ActionStates`| `` | Collected state of alarm handlers and child alarm collectors |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbAlarmCollector` |`FB_AlarmCollector`| `` | Alarm control |
| `s_fbAlmMoverDetectionFailed` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmNotAllMoverPositionsValid` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmExpectedAndDetectedMoversNotEqual` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmDCLinkVoltageNotOk` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmDriveStatus` |`FB_AlarmHandler`| `` |  |
| `s_fbXTSEnvironment` |`FB_TcIoXtsEnvironment`| `` | Needed for XTS Processing Unit - XTS diag and visu |
| `s_arrDCLinkVoltageModule` |`ARRAY[0..s_nMaxNrOfModules] OF UINT`| `` | actual DC link voltage of XTS module from COE update |
| `s_arrAux24VoltageModule` |`ARRAY[0..s_nMaxNrOfModules] OF UINT`| `` | actual aux 24 voltage of XTS module from COE update |
| `s_arrDeviceInfoModule` |`ARRAY[0..s_nMaxNrOfModules] OF UDINT`| `` | device info of XTS module from COE update |
| `s_arrDiagDataModule` |`ARRAY[0..s_nMaxNrOfModules] OF ST_AT2xxxDiagData`| `` | device info of XTS module from COE update |
| `s_bStaError` |`BOOL`| `` | Local variables |
| `s_nNrOfModules` |`DINT`| `` |  |
| `s_fTrackLenght` |`LREAL`| `` |  |
| `s_nModuleLoop` |`UINT`| `` |  |
| `s_bPowerOK` |`BOOL`| `` |  |
| `s_bIsInitialized` |`BOOL`| `` |  |
| `s_bStaAllPositionsValid` |`BOOL`| `` |  |
| `s_nMaxNrOfModules` |`DINT`| `100` |  |


## Methods

<details>
<summary><strong>_m_Alarms</strong></summary>

Handle alarms

</details>

<details>
<summary><strong>_m_Init</strong></summary>

Initialization, set initial data.

</details>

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

## Properties

<details>
<summary><strong>p_bEnvironmentReady</strong></summary>

```st
PROPERTY p_bEnvironmentReady : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_bStaIsInitialized</strong></summary>

```st
PROPERTY p_bStaIsInitialized
```

</details>

<details>
<summary><strong>p_fStaTrackLenght</strong></summary>

```st
PROPERTY p_fStaTrackLenght : = &#39;call&#39;}
```

</details>

