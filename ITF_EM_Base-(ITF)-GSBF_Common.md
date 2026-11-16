
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_EM_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/3_Equipment_Modules/Base/_DUTs/ITF_EM_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/3_Equipment_Modules/Base/_DUTs/ITF_EM_Base.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_EM_Base {
        <<interface>>
        +p_bReqEnable : BOOL
        +p_bReqReset : BOOL
        +p_bReqSimulation : BOOL
        +p_bStaSafetyOk : BOOL
        +p_itfAlarmCollector : ITF_AlarmCollector
        +p_itfAlarmCollector_Parent : ITF_AlarmCollector
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_EM_Base:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bReqEnable` | `BOOL` | Get 'Enabled'  status |
| `p_bReqReset` | `BOOL` | Request reset of all alarms. |
| `p_bReqSimulation` | `BOOL` | Simulation active status. |
| `p_bStaSafetyOk` | `BOOL` | Emergencystops are Ok |
| `p_itfAlarmCollector` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Property to get Alarm Collector status |
| `p_itfAlarmCollector_Parent` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Status of the Alarm Collector |
