# FB_AlarmHandler (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU)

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
    class FB_AlarmHandler {
        +i_bCmdSet: BOOL
        +i_stConfig: ST_AlarmHandler_Config
        +i_sMsgVar1: STRING(c_nMaxMessegeLength)
        +i_sMsgVar2: STRING(c_nMaxMessegeLength)
        +i_sMsgVar3: STRING(c_nMaxMessegeLength)
        +i_itfAlarmCollector: ITF_AlarmCollector_Connector
        +q_bStaActive: BOOL
        +q_bOsrStaActive: BOOL
        +q_bStaAbortActive: BOOL
        +q_bStaStopActive: BOOL
        +q_bStaHoldActive: BOOL
        +q_bStaSuspendActive: BOOL
        +q_bStaNoActionActive: BOOL
        +q_bOsrReset: BOOL
        +q_bOsfReset: BOOL
        +m_CmdActivate()
        +m_CmdReset()
        +m_CmdSet()
        +m_Main()
        +m_tcClear() HRESULT
        +m_tcCreate() HRESULT
        +m_tcCreateEx() HRESULT
        +m_tcRaise() HRESULT
        +m_AddHmi(): BOOL
        +p_bStaActive
        +p_bStaCmdSet
        +p_itfActMsgVar1
    }

    class FB_Base {
    }

    FB_AlarmHandler --|> FB_Base : extends

    class ITF_AlarmHandler {
        <<interface>>
    }

    FB_AlarmHandler ..|> ITF_AlarmHandler : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_AlarmHandler`

## Related Components

This POU uses the following components:- `FB_TcAlarm`- `FB_TcSourceInfo`- `ITF_AlarmCollector_Connector`- `ST_AlarmHandler_Config`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bCmdSet` |`BOOL`| `` | Activate message (1 = activate) |
| `i_stConfig` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `` |  |
| `i_sMsgVar1` |`STRING(c_nMaxMessegeLength)`| `` | 1th aditional alarm variable/text |
| `i_sMsgVar2` |`STRING(c_nMaxMessegeLength)`| `` | 2nd aditional alarm variable/text |
| `i_sMsgVar3` |`STRING(c_nMaxMessegeLength)`| `` | 3rd aditional alarm variable/text |
| `i_itfAlarmCollector` |`ITF_AlarmCollector_Connector`| `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaActive` |`BOOL`| `` | Alarm is active (1 = active) |
| `q_bOsrStaActive` |`BOOL`| `` |  |
| `q_bStaAbortActive` |`BOOL`| `` |  |
| `q_bStaStopActive` |`BOOL`| `` |  |
| `q_bStaHoldActive` |`BOOL`| `` |  |
| `q_bStaSuspendActive` |`BOOL`| `` |  |
| `q_bStaNoActionActive` |`BOOL`| `` |  |
| `q_bOsrReset` |`BOOL`| `` |  |
| `q_bOsfReset` |`BOOL`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bAlmActive` |`BOOL`| `` |  |
| `s_nAlmActivationTime` |`T_DCTIME64`| `` | ULINT; |
| `s_bCmdSet` |`BOOL`| `` |  |
| `s_bCmdSetUndelayed` |`BOOL`| `` |  |
| `s_bCmdReset` |`BOOL`| `` | Reset message (1 = reset) |
| `s_tonAlarmDelay` |`TON`| `` |  |
| `s_OsrCmdReset` |`R_TRIG`| `` |  |
| `s_OsfCmdReset` |`F_TRIG`| `` |  |
| `s_sMsgVar1` |`STRING(c_nMaxMessegeLength)`| `` | 1th aditional alarm variable/text |
| `s_sMsgVar2` |`STRING(c_nMaxMessegeLength)`| `` | 2nd aditional alarm variable/text |
| `s_sMsgVar3` |`STRING(c_nMaxMessegeLength)`| `` | 3rd aditional alarm variable/text |
| `s_bStaCmdSet` |`BOOL`| `` |  |
| `s_bStaDisabled` |`BOOL`| `` |  |
| `s_fbTcAlarm` |`FB_TcAlarm`| `` | TC alarm handler |
| `s_fbAlarmInfo` |`FB_TcSourceInfo`| `` | Store alarm info |
| `s_fbTcSourceInfo` |`FB_TcSourceInfo`| `(guid := TC_EVENT_CLASSES.ecLocation, nId := 0)` | Store location |
| `s_arrTcEvent_InfoMsgVar` |`ARRAY[1..3] OF FB_TcSourceInfo`| `` | Aditional alarm variable/text |
| `s_sAlarmTextTranslated` |`STRING`| `` |  |
| `s_bInitTCAlarmDone` |`BOOL`| `` |  |


## Methods

<details>
<summary><strong>_m_eAlarmSeverity_To_TcEventSeverity</strong> → TcEventSeverity</summary>

E alarm severity to tc event severity

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eAlarmSeverity` | `E_Alarm_Severity` | INPUT |  |

#### Returns
**TcEventSeverity**

</details>

<details>
<summary><strong>_m_Init</strong></summary>

Initialize component

</details>

<details>
<summary><strong>_m_tcInit</strong> → BOOL</summary>

Tc init

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_tcMain</strong></summary>

Tc main

</details>

<details>
<summary><strong>m_CmdActivate</strong></summary>

Methode to set the alarm with optional message texts, without delay time

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sMsgVar1` | `STRING(c_nMaxMessegeLength)` | INPUT |  |
| `i_sMsgVar2` | `STRING(c_nMaxMessegeLength)` | INPUT |  |
| `i_sMsgVar3` | `STRING(c_nMaxMessegeLength)` | INPUT |  |

</details>

<details>
<summary><strong>m_CmdReset</strong></summary>

Methode to reset the alarm

</details>

<details>
<summary><strong>m_CmdSet</strong></summary>

Methode to set the alarm with optional message texts

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sMsgVar1` | `STRING(c_nMaxMessegeLength)` | INPUT |  |
| `i_sMsgVar2` | `STRING(c_nMaxMessegeLength)` | INPUT |  |
| `i_sMsgVar3` | `STRING(c_nMaxMessegeLength)` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the Alarm handler

</details>

<details>
<summary><strong>m_tcClear</strong> → HRESULT</summary>

This method sets the alarm state to Not Raised.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bResetConfirmation` | `BOOL` | INPUT |  |

#### Returns
**HRESULT**

</details>

<details>
<summary><strong>m_tcCreate</strong> → HRESULT</summary>

This method creates an alarm instance in the EventLogger for the conventional alarm handler

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fbAlarmInfo` | `FB_TcSourceInfo` | INPUT |  |
| `i_fbSourceInfo` | `FB_TcSourceInfo` | INPUT |  |
| `i_eSeverity` | `TcEventSeverity` | INPUT |  |
| `i_bWithConfirmation` | `BOOL` | INPUT |  |

#### Returns
**HRESULT**

</details>

<details>
<summary><strong>m_tcCreateEx</strong> → HRESULT</summary>

Tc create ex

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_stAlarmEntry` | `Tc3_EventLogger.TcEventEntry` | INPUT |  |
| `i_fbSourceInfo` | `FB_TcSourceInfo` | INPUT |  |
| `i_bWithConfirmation` | `BOOL` | INPUT |  |

#### Returns
**HRESULT**

</details>

<details>
<summary><strong>m_tcRaise</strong> → HRESULT</summary>

Tc raise

#### Returns
**HRESULT**

</details>

## Properties

<details>
<summary><strong>p_bStaActive</strong></summary>

```st
PROPERTY p_bStaActive
```

</details>

<details>
<summary><strong>p_bStaCmdSet</strong></summary>

```st
PROPERTY p_bStaCmdSet
```

</details>

<details>
<summary><strong>p_itfActMsgVar1</strong></summary>

```st
PROPERTY p_itfActMsgVar1
```

</details>

<details>
<summary><strong>p_itfActMsgVar2</strong></summary>

```st
PROPERTY p_itfActMsgVar2
```

</details>

<details>
<summary><strong>p_itfActMsgVar3</strong></summary>

```st
PROPERTY p_itfActMsgVar3
```

</details>

<details>
<summary><strong>p_itfSourceInfo</strong></summary>

```st
PROPERTY p_itfSourceInfo
```

</details>

<details>
<summary><strong>p_nActActivationTime</strong></summary>

```st
PROPERTY p_nActActivationTime
```

</details>

<details>
<summary><strong>p_nActID</strong></summary>

```st
PROPERTY p_nActID
```

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

```st
PROPERTY p_rstConfig
```

</details>

<details>
<summary><strong>p_sActMsgVar1</strong></summary>

```st
PROPERTY p_sActMsgVar1
```

</details>

<details>
<summary><strong>p_sActMsgVar2</strong></summary>

```st
PROPERTY p_sActMsgVar2
```

</details>

<details>
<summary><strong>p_sActMsgVar3</strong></summary>

```st
PROPERTY p_sActMsgVar3
```

</details>

<details>
<summary><strong>p_sStaAlarmTextTranslated</strong></summary>

```st
PROPERTY p_sStaAlarmTextTranslated : STRING
```

</details>

