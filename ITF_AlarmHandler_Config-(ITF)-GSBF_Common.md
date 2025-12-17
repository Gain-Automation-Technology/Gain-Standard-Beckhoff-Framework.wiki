
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_AlarmHandler_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_AlarmHandler_Config {
        <<interface>>
        +p_bCfgAutoReset : BOOL
        +p_bCfgEnable : BOOL
        +p_eCfgSeverity : E_Alarm_Severity
        +p_nCfgId : LINT
        +p_stCfgEventEntry : TcEventEntry
        +p_tmCfgDelay : TIME
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_AlarmHandler_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bCfgAutoReset` | `BOOL` | If true, the alarm will reset itself when CmdRaise is inactive. |
| `p_bCfgEnable` | `BOOL` | If true, the alarm is enabled. |
| `p_eCfgSeverity` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GSBF_Common) |  |
| `p_nCfgId` | `LINT` | Optional event Id |
| `p_stCfgEventEntry` | `TcEventEntry` | Optional. Event entry |
| `p_tmCfgDelay` | `TIME` | Alarm delay time |
