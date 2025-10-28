

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_AlarmCollector (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/FB_AlarmCollector.TcPOU](GBL/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/FB_AlarmCollector.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_AlarmCollector {
        +m_AddAlarmCollector()
        +m_AddAlarmHandler()
        +m_CmdClear()
        +m_GetActiveAlarms()
        +m_GetCfgEventEntries()
        +m_Main()
        +p_bStaDisabled
        +p_bStaRaised
        +p_eAlarmState
        +p_nStaNrOfAlarmHandlers
        +p_raitfAlarmHandlers
        +p_stCfgEventEntry
        +p_sInstancePath : FB_Base
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector
        +q_bReqReset : BOOL
        +q_bOsrReset : BOOL
        +q_bOsfReset : BOOL
    }

    class FB_BaseExt {
    }

    FB_AlarmCollector --|> FB_BaseExt : extends

    class ITF_AlarmCollector {
        <<interface>>
    }

    FB_AlarmCollector ..|> ITF_AlarmCollector : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_AlarmCollector | m_AddAlarmCollector | Method | Method to assign a child alarm collector to the list of child alarm collectors at the alarm collector |
| FB_AlarmCollector | m_AddAlarmHandler | Method | Method to assign an alarm handler to the list of alarm handlers at the alarm collector |
| FB_AlarmCollector | m_CmdClear | Method | Methode to clear all the raised alarms |
| FB_AlarmCollector | m_GetActiveAlarms | Method | Get all alarms with a higher or same severity level as i_eMinSeverity |
| FB_AlarmCollector | m_GetCfgEventEntries | Method | Get cfg event entries |
| FB_AlarmCollector | m_Main | Method | Main method of the Alarm collector |
| FB_AlarmCollector | p_bStaDisabled | Property |  |
| FB_AlarmCollector | p_bStaRaised | Property |  |
| FB_AlarmCollector | p_eAlarmState | Property |  |
| FB_AlarmCollector | p_nStaNrOfAlarmHandlers | Property |  |
| FB_AlarmCollector | p_raitfAlarmHandlers | Property |  |
| FB_AlarmCollector | p_stCfgEventEntry | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | `TRUE` | Enable (1 = enabled) |
| `i_bReqReset` | `BOOL` | `` | Reset message (1 = reset) |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | `` | Interface to parent alarm collector |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bReqReset` | `BOOL` | `` |  |
| `q_bOsrReset` | `BOOL` | `` |  |
| `q_bOsfReset` | `BOOL` | `` |  |



## Methods

<details>
<summary><strong>m_AddAlarmCollector</strong> → BOOL</summary>

Method to assign a child alarm collector to the list of child alarm collectors at the alarm collector
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAlarmCollector` | `ITF_AlarmCollector` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_AddAlarmHandler</strong> → BOOL</summary>

Method to assign an alarm handler to the list of alarm handlers at the alarm collector
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAlarmHandler` | `ITF_AlarmHandler` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_CmdClear</strong></summary>

Methode to clear all the raised alarms
</details>
<details>
<summary><strong>m_GetActiveAlarms</strong> → UINT</summary>

Get all alarms with a higher or same severity level as i_eMinSeverity
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eMinSeverity` | `E_Alarm_Severity` | INPUT |  |
| `i_eMaxSeverity` | `E_Alarm_Severity` | INPUT |  |
| `q_aitfAlarms` | `ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ITF_AlarmHandler` | OUTPUT |  |
#### Returns
**UINT**
</details>
<details>
<summary><strong>m_GetCfgEventEntries</strong> → ARRAY[1..10] OF TcEventEntry</summary>

Get cfg event entries
#### Returns
**ARRAY[1..10] OF TcEventEntry**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the Alarm collector
</details>
