
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Base/_DUTs/ITF_CM_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Base/_DUTs/ITF_CM_Base.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Base {
        <<interface>>
        +p_aitfAddOns : ARRAY[1..10] OF ITF_CM_AddOn
        +p_bReqEnable : BOOL
        +p_bReqSimulation : BOOL
        +p_eAlarmState : E_Alarm_Severity
        +p_itfAlarmCollector : ITF_AlarmCollector
        +m_AddAddOn()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Base:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_aitfAddOns` | [ARRAY[1..10] OF ITF_CM_AddOn](ITF_CM_AddOn-%28ITF%29-GSBF_Common) | Get all addons |
| `p_bReqEnable` | `BOOL` | Get 'Enabled'  status |
| `p_bReqSimulation` | `BOOL` | Simulation active status. |
| `p_eAlarmState` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Highest active alarm state |
| `p_itfAlarmCollector` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Get/Set configuration |
## Methods

<details>
<summary><strong>m_AddAddOn</strong></summary>

Add AddOn (I_CM_ServoAddOn)

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | [ITF_CM_AddOn](ITF_CM_AddOn-%28ITF%29-GSBF_Common) | INPUT | Interface I_CM_AddOn |

</details>

