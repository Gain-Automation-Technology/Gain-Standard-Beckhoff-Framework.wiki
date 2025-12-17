
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Base/_DUTs/ITF_CM_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Base/_DUTs/ITF_CM_Base.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Base {
        <<interface>>
        +p_bAlwManualCtrl : bool
        +p_bStaEnable : BOOL
        +p_eAlarmState : E_Alarm_Severity
        +p_itfAlarmCollector : ITF_AlarmCollector
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Base:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bAlwManualCtrl` | `bool` | Get 'Allow Manual Control'  status |
| `p_bStaEnable` | `BOOL` | Get 'Enabled'  status |
| `p_eAlarmState` | [E_Alarm_Severity](GSBF_Common/DUTs/E_Alarm_Severity) | Highest active alarm state |
| `p_itfAlarmCollector` | [ITF_AlarmCollector](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/_DUTs/ITF_AlarmCollector) | Get/Set configuration |
