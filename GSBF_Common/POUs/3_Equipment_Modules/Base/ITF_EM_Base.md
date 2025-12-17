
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
        +p_bStaEnable : BOOL
        +p_bStaSimulation_On : BOOL
        +p_itfAlarmCollector : ITF_AlarmCollector
        +p_rstStaPackML : REFERENCE TO ST_PackML_Status
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_EM_Base:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bStaEnable` | `BOOL` | Get 'Enabled'  status |
| `p_bStaSimulation_On` | `BOOL` |  |
| `p_itfAlarmCollector` | [ITF_AlarmCollector](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/_DUTs/ITF_AlarmCollector) | Property to get Alarm Collector status |
| `p_rstStaPackML` | [REFERENCE TO ST_PackML_Status](GSBF_Common/DUTs/ST_PackML_Status) |  |
