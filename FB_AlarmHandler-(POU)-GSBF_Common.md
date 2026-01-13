
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU)


# FB_AlarmHandler (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

Function to handle all functionality of an alarm, such as setting, resetting, delay time

## Class Diagram
```mermaid
classDiagram
    class FB_AlarmHandler {
        +i_bCmdRaise : BOOL
        +i_sMessage : STRING(Param_Alarms.c_nMaxMessageLength)
        +i_itfAlarmCollector : ITF_AlarmCollector
        +p_bStaClearable : BOOL
        +p_bStaEnabled : BOOL
        +p_bStaRaised : BOOL
        +p_eAlarmState : E_Alarm_Severity
        +p_itfAlarmCollector : ITF_AlarmCollector
        +p_itfConfig : ITF_AlarmHandler_Config
        +p_sEventText : STRING(255)
        +p_stIpSourceInfo : I_TcSourceInfo
        +p_tmTimeCleared : LTIME
        +p_tmTimeRaised : LTIME
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddExtension() : BOOL
        +m_CmdClear()
        +m_CmdRaise()
        +m_Main()
        +m_Update()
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
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bCmdRaise` | `BOOL` |  | True: Raise message after delay time |
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` |  | Aditional alarm variable/text |
| `i_itfAlarmCollector` | `ITF_AlarmCollector` |  | Connection to alarm collector |











## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaClearable` | `BOOL` |  | Alarm can be cleared |
| `p_bStaEnabled` | `BOOL` |  | Alarm is enabled |
| `p_bStaRaised` | `BOOL` |  | Alarm is raised |
| `p_eAlarmState` | `E_Alarm_Severity` |  | Active alarm state |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` |  | Gets the interface to the configuration |
| `p_itfConfig` | `ITF_AlarmHandler_Config` |  | Gets the interface to the configuration |
| `p_sEventText` | `STRING(255)` |  | Additional event text of the alarm |
| `p_stIpSourceInfo` | `I_TcSourceInfo` |  | Interface to the alarm source |
| `p_tmTimeCleared` | `LTIME` |  | Tiime when alarm is cleared |
| `p_tmTimeRaised` | `LTIME` |  | Time when alarm is raised |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_AddExtension</strong> → BOOL</summary>

Add a extension to the alarm handler<br>Returns TRUE when extension is added or is already added<br>Returns FALSE when extension buffer is full
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_ItfExtension` | `ITF_AlarmHandlerExtension` | INPUT | Extension interface |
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

Auto-generated description for Update.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRaise` | `BOOL` | INPUT | True: Raise message after delay time |
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | INPUT | Aditional alarm variable/text |
</details>
