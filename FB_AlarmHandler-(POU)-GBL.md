

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_AlarmHandler (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU](GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Methods](#methods)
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


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_AlarmHandler | m_AddExtension | Method | Add a extension to the alarm handler Returns TRUE when extension is added or is already added Returns FALSE when extension buffer is full |
| FB_AlarmHandler | m_CmdClear | Method | Methode to reset the alarm |
| FB_AlarmHandler | m_CmdRaise | Method | Methode to set the alarm with optional message texts, with adjustable delay time |
| FB_AlarmHandler | m_Main | Method | Main method of the Alarm handler |
| FB_AlarmHandler | m_Update | Method | Set value |
| FB_AlarmHandler | p_bStaClearable | Property |  |
| FB_AlarmHandler | p_bStaEnabled | Property |  |
| FB_AlarmHandler | p_bStaRaised | Property |  |
| FB_AlarmHandler | p_eAlarmState | Property |  |
| FB_AlarmHandler | p_itfAlarmCollector | Property |  |
| FB_AlarmHandler | p_itfConfig | Property |  |
| FB_AlarmHandler | p_sEventText | Property |  |
| FB_AlarmHandler | p_stIpSourceInfo | Property |  |
| FB_AlarmHandler | p_tmTimeCleared | Property |  |
| FB_AlarmHandler | p_tmTimeRaised | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bCmdRaise` | `BOOL` | `` | True: Raise message after delay time |
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | `` | Aditional alarm variable/text |
| `i_itfAlarmCollector` | `ITF_AlarmCollector` | `` | Connection to alarm collector |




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
