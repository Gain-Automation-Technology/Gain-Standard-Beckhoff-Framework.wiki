
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Base/FB_CM_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Base/FB_CM_Base.TcPOU)


# FB_CM_Base (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

This functionblock is the base for the Control Modules (CM). <br>With this functionblock, the modules and alarms can be enabled. <br>It also gives the possibility to reset the alarms and to allow manual control from a HMI Block. <br>Also, the requested mode of operation for the Control Module is taken as an input. <br>Finally, the function indicates whether the Module is enabled or disabled.

## Class Diagram
```mermaid
classDiagram
    class FB_CM_Base {
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_bReqSimulation : BOOL
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector
        +p_aitfAddOns : ARRAY[1..10] OF ITF_CM_AddOn
        +p_bReqEnable : BOOL
        +p_bReqReset : BOOL
        +p_bReqSimulation : BOOL
        +p_eAlarmState : E_Alarm_Severity
        +p_itfAlarmCollector : ITF_AlarmCollector
        +p_itfAlarmCollector_Parent : ITF_AlarmCollector
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddAddOn()
        +m_Main()
    }

    class FB_BaseExt {
    }

    FB_CM_Base --|> FB_BaseExt : extends

    class ITF_CM_Base {
        <<interface>>
    }

    FB_CM_Base ..|> ITF_CM_Base : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` |  | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` | `BOOL` |  | Request reset of all alarms. |
| `i_bReqSimulation` | `BOOL` |  | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` |  | Interface of the parent alarm collector |











## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_aitfAddOns` | `ARRAY[1..10] OF ITF_CM_AddOn` |  | Get all addons |
| `p_bReqEnable` | `BOOL` |  | Get 'Enabled' status. |
| `p_bReqReset` | `BOOL` |  | Request reset of all alarms. |
| `p_bReqSimulation` | `BOOL` |  | Simulation active status. |
| `p_eAlarmState` | `E_Alarm_Severity` |  | Highest active alarm state |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` |  | Status of the Alarm Collector |
| `p_itfAlarmCollector_Parent` | `ITF_AlarmCollector` |  | Status of the Alarm Collector |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_AddAddOn</strong></summary>

Add AddOn (I_CM_ServoAddOn)
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | `ITF_CM_AddOn` | INPUT | Interface I_CM_AddOn |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
