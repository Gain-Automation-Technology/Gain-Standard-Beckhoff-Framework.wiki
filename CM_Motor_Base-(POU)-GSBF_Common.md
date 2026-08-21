
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/CM_Motor_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/CM_Motor_Base.TcPOU)


# CM_Motor_Base (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

CM_MotorDol is used for controlling Direct On Line (DOL) motors.<br>This control module needs as input the configuration (ST_CM_MotorDol_Config) of the motor.<br>In this configuration the different configurations of the digital inputs and outputs can be set, as well as multiple delays and whether there are thermal contacts or feedback contacts available.<br>The control module gives as output whether the motor is ready, moving in reverse, moving forward or is at standstill.<br>This control module also gives the possibility to move the motor forwards, in reverse or stop the motor.

## Class Diagram
```mermaid
classDiagram
    class CM_Motor_Base {
        +i_bReqEnable : BOOL [FB_CM_Base]
        +i_bReqReset : BOOL [FB_CM_Base]
        +i_bReqSimulation : BOOL [FB_CM_Base]
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_CM_Base]
        +p_bStaReady : BOOL
        +p_bStaRunningFwd : BOOL
        +p_bStaRunningRev : BOOL
        +p_bStaStandstill : BOOL
        +p_aitfAddOns : ARRAY[1..10] OF ITF_CM_AddOn [FB_CM_Base]
        +p_bReqEnable : BOOL [FB_CM_Base]
        +p_bReqReset : BOOL [FB_CM_Base]
        +p_bReqSimulation : BOOL [FB_CM_Base]
        +p_eAlarmState : E_Alarm_Severity [FB_CM_Base]
        +p_itfAlarmCollector : ITF_AlarmCollector [FB_CM_Base]
        +p_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_CM_Base]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_StartFwd()
        +m_StartRev()
        +m_Stop()
        +m_AddAddOn() : ITF_CM_AddOn [FB_CM_Base]
        +m_Main() : INT [FB_CM_Base]
    }

    class FB_CM_Base {
    }

    CM_Motor_Base --|> FB_CM_Base : extends

    class ITF_CM_Motor_Base {
        <<interface>>
    }

    CM_Motor_Base ..|> ITF_CM_Motor_Base : implements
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
| `p_bStaReady` | `BOOL` |  | Get a BOOLEAN indicating whether the motor is ready or not |
| `p_bStaRunningFwd` | `BOOL` |  | Get a BOOLEAN indicating whether the motor is moving forward or not |
| `p_bStaRunningRev` | `BOOL` |  | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| `p_bStaStandstill` | `BOOL` |  | Get a BOOLEAN indicating whether the motor is in standstill or not |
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
<summary><strong>m_StartFwd</strong></summary>

Start moving the motor forward.<br>Returns TRUE when motor is running forward
</details>
<details>
<summary><strong>m_StartRev</strong></summary>

Start moving the motor in reverse<br>Returns TRUE if motor is running in reverse
</details>
<details>
<summary><strong>m_Stop</strong></summary>

Stop the motor. <br>Returns TRUE if motor has stopped.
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
