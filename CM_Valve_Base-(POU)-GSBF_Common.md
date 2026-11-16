
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/CM_Valve_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/CM_Valve_Base.TcPOU)


# CM_Valve_Base (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

CM_Valve is used for controlling a Valve. This can be a single valve as wel as bistable valve.<br>Several config bits are used to configure the valve and the 2 feedbacksignals.<br>If the feedbacksignals are configured as FALSE, feedbacksignals are simulated trough a timer.<br>2 corresponding inputs and 2 corresponding outputs are defined in the code.<br>These 2 inputs and 2 outputs has to be linked to be able to use them.

## Class Diagram
```mermaid
classDiagram
    class CM_Valve_Base {
        +i_bReqEnable : BOOL [FB_CM_Base]
        +i_bReqReset : BOOL [FB_CM_Base]
        +i_bReqSimulation : BOOL [FB_CM_Base]
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_CM_Base]
        +p_bStaPosOff : BOOL
        +p_bStaPosOn : BOOL
        +p_bStaPosReleased : BOOL
        +p_aitfAddOns : ARRAY[1..10] OF ITF_CM_AddOn [FB_CM_Base]
        +p_bReqEnable : BOOL [FB_CM_Base]
        +p_bReqReset : BOOL [FB_CM_Base]
        +p_bReqSimulation : BOOL [FB_CM_Base]
        +p_eAlarmState : E_Alarm_Severity [FB_CM_Base]
        +p_itfAlarmCollector : ITF_AlarmCollector [FB_CM_Base]
        +p_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_CM_Base]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Off()
        +m_On()
        +m_Release()
        +m_AddAddOn() : ITF_CM_AddOn [FB_CM_Base]
        +m_Main() : INT [FB_CM_Base]
    }

    class FB_CM_Base {
    }

    CM_Valve_Base --|> FB_CM_Base : extends

    class ITF_CM_Valve_Base {
        <<interface>>
    }

    CM_Valve_Base ..|> ITF_CM_Valve_Base : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` | FB_CM_Base | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` | `BOOL` | FB_CM_Base | Request reset of all alarms. |
| `i_bReqSimulation` | `BOOL` | FB_CM_Base | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | FB_CM_Base | Interface of the parent alarm collector |











## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaPosOff` | `BOOL` |  | Get the status of the valve when in OFF position. Returns TRUE when valve in OFF position, return FALSE when valve is not in OFF Position |
| `p_bStaPosOn` | `BOOL` |  | Get the status of the valve when in ON position. Returns TRUE when valve in ON position, return FALSE when valve is not in ON Position |
| `p_bStaPosReleased` | `BOOL` |  | Get the status of the valve when released. Returns TRUE when valve is released, return FALSE when valve is not released |
| `p_aitfAddOns` | `ARRAY[1..10] OF ITF_CM_AddOn` | FB_CM_Base | Get all addons |
| `p_bReqEnable` | `BOOL` | FB_CM_Base | Get 'Enabled' status. |
| `p_bReqReset` | `BOOL` | FB_CM_Base | Request reset of all alarms. |
| `p_bReqSimulation` | `BOOL` | FB_CM_Base | Simulation active status. |
| `p_eAlarmState` | `E_Alarm_Severity` | FB_CM_Base | Highest active alarm state |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Off</strong></summary>

Switch the valve off. <br>Returns TRUE if Valvue is in OFF position
</details>
<details>
<summary><strong>m_On</strong></summary>

Switch the valve on. <br>Returns TRUE IF Valvue is in ON position.
</details>
<details>
<summary><strong>m_Release</strong></summary>

Release the valve, the commands s_bCmdOn and s_bCmdOff will both be set to FALSE. <br> Returns TRUE if valve is in released or unknown position
</details>
<details>
<summary><strong>m_AddAddOn <em>(inherited from <a href="FB_CM_Base-%28POU%29-GSBF_Common">FB_CM_Base</a>)</em></strong> → <a href="ITF_CM_AddOn-%28ITF%29-GSBF_Common">ITF_CM_AddOn</a></summary>

Add AddOn (I_CM_ServoAddOn)
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | `ITF_CM_AddOn` | INPUT | Interface I_CM_AddOn |
#### Returns
**ITF_CM_AddOn**
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_CM_Base-%28POU%29-GSBF_Common">FB_CM_Base</a>)</em></strong> → INT</summary>

Main method of the FB
#### Returns
**INT**
</details>
