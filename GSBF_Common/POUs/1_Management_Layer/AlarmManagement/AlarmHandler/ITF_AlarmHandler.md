
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_AlarmHandler (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_AlarmHandler {
        <<interface>>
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
        +m_AddExtension() BOOL
        +m_CmdClear()
        +m_CmdRaise()
        +m_Update()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_AlarmHandler:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bStaClearable` | `BOOL` | Alarm can be cleared |
| `p_bStaEnabled` | `BOOL` | Alarm is enabled |
| `p_bStaRaised` | `BOOL` | If true, the alarm is raised/active. |
| `p_eAlarmState` | [E_Alarm_Severity](GSBF_Common/DUTs/E_Alarm_Severity) | Active alarm state |
| `p_itfAlarmCollector` | [ITF_AlarmCollector](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/_DUTs/ITF_AlarmCollector) | Gets the interface to the configuration |
| `p_itfConfig` | [ITF_AlarmHandler_Config](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config) | Gets the interface to the configuration |
| `p_sEventText` | `STRING(255)` | Additional event text of the alarm |
| `p_stIpSourceInfo` | `I_TcSourceInfo` | Interface to the alarm source |
| `p_tmTimeCleared` | `LTIME` | Tiime when alarm is cleared |
| `p_tmTimeRaised` | `LTIME` | Time when alarm is raised |
## Methods

<details>
<summary><strong>m_AddExtension</strong> → BOOL</summary>

Auto-generated description for AddExtension (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_ItfExtension` | [ITF_AlarmHandlerExtension](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandlerExtension) | INPUT |  |

#### Returns
**BOOL** - s BOOL).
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
<summary><strong>m_Update</strong></summary>

Auto-generated description for Update.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRaise` | `BOOL` | INPUT | True: Raise message after delay time |
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | INPUT | Aditional alarm variable/text |

</details>

