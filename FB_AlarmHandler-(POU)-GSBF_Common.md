
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU)

# FB_AlarmHandler (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_AlarmHandler {
        +m_AddExtension()
        +m_CmdClear()
        +m_CmdRaise()
        +m_Main()
        +m_Update()
        +p_bStaClearable
        +p_bStaEnabled
        +p_bStaRaised
        +p_eAlarmState
        +p_itfAlarmCollector
        +p_itfConfig
        +p_sEventText
        +p_stIpSourceInfo
        +p_tmTimeCleared
        +p_tmTimeRaised
        +p_sInstancePath : FB_Base
        +i_bCmdRaise : BOOL
        +i_sMessage : STRING(Param_Alarms.c_nMaxMessageLength)
        +i_itfAlarmCollector : ITF_AlarmCollector
        +s_fbConfig : FB_AlarmHandler_Config
        +s_itfConfig : ITF_AlarmHandler_Config
        +s_aistExtensions : ARRAY[1..Param_Alarms.c_nMaxNumberHandlerExtentions] OF ITF_AlarmHandlerExtension
        +s_nNrOfExtensions : UINT
        +s_fbTcAlarm : FB_TcAlarm
        +s_stEventEntry : TcEventEntry
        +s_itfAlarmCollector : ITF_AlarmCollector
        +s_sEventText : STRING(Param_Alarms.c_nMaxMessageLength)
        +s_tonRaiseDelay : TON
        +s_bStaRaising : BOOL
        +s_bStaClearing : BOOL
        +s_bInitAlarmDone : BOOL
    }

    class FB_BaseExt {
    }

    FB_AlarmHandler --|> FB_BaseExt : extends

    class ITF_AlarmHandler {
        <<interface>>
    }

    FB_AlarmHandler ..|> ITF_AlarmHandler : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bCmdRaise | Input | BOOL | FB_AlarmHandler | True: Raise message after delay time |
| [i_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Input | ITF_AlarmCollector | FB_AlarmHandler | Connection to alarm collector |
| i_sMessage | Input | STRING(Param_Alarms.c_nMaxMessageLength) | FB_AlarmHandler | Aditional alarm variable/text |
| m_AddExtension | Method | BOOL | FB_AlarmHandler | Add a extension to the alarm handler Returns TRUE when extension is added or is already added Returns FALSE when extension buffer is full |
| m_CmdClear | Method |  | FB_AlarmHandler | Methode to reset the alarm |
| m_CmdRaise | Method |  | FB_AlarmHandler | Methode to set the alarm with optional message texts, with adjustable delay time |
| m_Main | Method |  | FB_AlarmHandler | Main method of the Alarm handler |
| m_Update | Method |  | FB_AlarmHandler | Set value |
| p_bStaClearable | Property | BOOL | FB_AlarmHandler | Alarm can be cleared |
| p_bStaEnabled | Property | BOOL | FB_AlarmHandler | Alarm is enabled |
| p_bStaRaised | Property | BOOL | FB_AlarmHandler | Alarm is raised |
| [p_eAlarmState](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Property | E_Alarm_Severity | FB_AlarmHandler | Active alarm state |
| [p_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Property | ITF_AlarmCollector | FB_AlarmHandler | Gets the interface to the configuration |
| [p_itfConfig](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler_Config | FB_AlarmHandler | Gets the interface to the configuration |
| p_sEventText | Property | STRING(255) | FB_AlarmHandler | Additional event text of the alarm |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_stIpSourceInfo | Property | I_TcSourceInfo | FB_AlarmHandler | Interface to the alarm source |
| p_tmTimeCleared | Property | LTIME | FB_AlarmHandler | Tiime when alarm is cleared |
| p_tmTimeRaised | Property | LTIME | FB_AlarmHandler | Time when alarm is raised |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bCmdRaise` | `BOOL` | True: Raise message after delay time |
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | Aditional alarm variable/text |
| `i_itfAlarmCollector` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Connection to alarm collector |



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fbConfig` | [FB_AlarmHandler_Config](FB_AlarmHandler_Config-%28POU%29-GSBF_Common) | Configuration struct as an function block |
| `s_itfConfig` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) |  |
| `s_aistExtensions` | [ARRAY[1..Param_Alarms.c_nMaxNumberHandlerExtentions] OF ITF_AlarmHandlerExtension](ITF_AlarmHandlerExtension-%28ITF%29-GSBF_Common) |  |
| `s_nNrOfExtensions` | `UINT` | Actual number of extensions |
| `s_fbTcAlarm` | `FB_TcAlarm` |  |
| `s_stEventEntry` | `TcEventEntry` |  |
| `s_itfAlarmCollector` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) |  |
| `s_sEventText` | `STRING(Param_Alarms.c_nMaxMessageLength)` | 1th aditional alarm variable/text |
| `s_tonRaiseDelay` | `TON` |  |
| `s_bStaRaising` | `BOOL` | To identify if this alarm can be cleared. |
| `s_bStaClearing` | `BOOL` | to identify is the alarm is being cleared. |
| `s_bInitAlarmDone` | `BOOL` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaClearable` | `BOOL` | FB_AlarmHandler | Alarm can be cleared |
| `p_bStaEnabled` | `BOOL` | FB_AlarmHandler | Alarm is enabled |
| `p_bStaRaised` | `BOOL` | FB_AlarmHandler | Alarm is raised |
| `p_eAlarmState` | `E_Alarm_Severity` | FB_AlarmHandler | Active alarm state |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` | FB_AlarmHandler | Gets the interface to the configuration |
| `p_itfConfig` | `ITF_AlarmHandler_Config` | FB_AlarmHandler | Gets the interface to the configuration |
| `p_sEventText` | `STRING(255)` | FB_AlarmHandler | Additional event text of the alarm |
| `p_stIpSourceInfo` | `I_TcSourceInfo` | FB_AlarmHandler | Interface to the alarm source |
| `p_tmTimeCleared` | `LTIME` | FB_AlarmHandler | Tiime when alarm is cleared |
| `p_tmTimeRaised` | `LTIME` | FB_AlarmHandler | Time when alarm is raised |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_AddExtension</strong> → BOOL</summary>

Add a extension to the alarm handler
Returns TRUE when extension is added or is already added
Returns FALSE when extension buffer is full
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_ItfExtension` | `ITF_AlarmHandlerExtension` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_CmdClear</strong></summary>

Methode to reset the alarm
</details>
<details>
<summary><strong>m_CmdRaise</strong></summary>

Methode to set the alarm with optional message texts, with adjustable delay time
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | INPUT |  |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the Alarm handler
</details>
<details>
<summary><strong>m_Update</strong></summary>

Set value
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRaise` | `BOOL` | INPUT |  |
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | INPUT |  |
</details>
