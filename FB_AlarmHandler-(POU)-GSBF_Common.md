
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU)


# FB_AlarmHandler (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

Function to handle all functionality of an alarm, such as setting, resetting, delay time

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
    }

    class FB_BaseExt {
    }

    FB_AlarmHandler --|> FB_BaseExt : extends

    class ITF_AlarmHandler {
        <<interface>>
    }

    FB_AlarmHandler ..|> ITF_AlarmHandler : implements
```





## Inputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bCmdRaise` | `BOOL` | True: Raise message after delay time |
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | Aditional alarm variable/text |
| `i_itfAlarmCollector` | `ITF_AlarmCollector` | Connection to alarm collector |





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
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | INPUT | Aditional alarm variable/text |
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
| `i_bCmdRaise` | `BOOL` | INPUT | True: Raise message after delay time |
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | INPUT | Aditional alarm variable/text |
</details>
