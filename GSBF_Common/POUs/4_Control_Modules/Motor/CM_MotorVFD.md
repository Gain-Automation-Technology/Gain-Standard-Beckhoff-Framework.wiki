
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD.TcPOU)


# CM_MotorVFD (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

CM_MotorDol is used for controlling Direct On Line (DOL) motors.
This control module needs as input the configuration (ST_CM_MotorDol_Config) of the motor.
In this configuration the different configurations of the digital inputs and outputs can be set, as well as multiple delays and whether there are thermal contacts or feedback contacts available.
The control module gives as output whether the motor is ready, moving in reverse, moving forward or is at standstill.
This control module also gives the possibility to move the motor forwards, in reverse or stop the motor.

## Class Diagram
```mermaid
classDiagram
    class CM_MotorVFD {
        +i_bReqEnable : BOOL [FB_CM_Base]
        +i_bReqReset : BOOL [FB_CM_Base]
        +i_bAlwManualCtrl : BOOL [FB_CM_Base]
        +i_bReqSimulation : BOOL [FB_CM_Base]
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_CM_Base]
        +p_fActCurrent : LREAL
        +p_fActSpeed : LREAL
        +p_fReqRampDown : LREAL
        +p_fReqRampUp : LREAL
        +p_fReqSpeed : LREAL
        +p_itfAlarms : ITF_CM_MotorVFD_Alarms
        +p_itfConfig : ITF_CM_MotorVFD_Config
        +p_itfHardware : ITF_CM_MotorVFD_Hardware
        +p_itfStatistics : ITF_CM_Motor_Base_Statistics
        +p_bStaReady : BOOL [CM_Motor_Base]
        +p_bStaRunningFwd : BOOL [CM_Motor_Base]
        +p_bStaRunningRev : BOOL [CM_Motor_Base]
        +p_bStaStandstill : BOOL [CM_Motor_Base]
        +p_bAlwManualCtrl : bool [FB_CM_Base]
        +p_bStaEnable : BOOL [FB_CM_Base]
        +p_eAlarmState : E_Alarm_Severity [FB_CM_Base]
        +p_itfAlarmCollector : ITF_AlarmCollector [FB_CM_Base]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_StartFwd() [CM_Motor_Base]
        +m_StartRev() [CM_Motor_Base]
        +m_Stop() [CM_Motor_Base]
        +m_AddHmi() : ITF_Hmi_Base [FB_CM_Base]
        +m_Main() [FB_CM_Base]
    }

    class CM_Motor_Base {
    }

    CM_MotorVFD --|> CM_Motor_Base : extends

    class ITF_CM_MotorVFD {
        <<interface>>
    }

    CM_MotorVFD ..|> ITF_CM_MotorVFD : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` | FB_CM_Base | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` | `BOOL` | FB_CM_Base | Request reset of all alarms. |
| `i_bAlwManualCtrl` | `BOOL` | FB_CM_Base | Allow manual control from HMI block |
| `i_bReqSimulation` | `BOOL` | FB_CM_Base | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | FB_CM_Base | Interface of the parent alarm collector |









## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_fActCurrent` | `LREAL` |  | Actual speed |
| `p_fActSpeed` | `LREAL` |  | Actual speed |
| `p_fReqRampDown` | `LREAL` |  | Ramp up time in seconds from minimum output value to maximum output value |
| `p_fReqRampUp` | `LREAL` |  | Ramp up time in seconds from minimum output value to maximum output value |
| `p_fReqSpeed` | `LREAL` |  | Set speed to drive |
| `p_itfAlarms` | `ITF_CM_MotorVFD_Alarms` |  | Gets the interface to the alarms |
| `p_itfConfig` | `ITF_CM_MotorVFD_Config` |  | Gets the interface to the configuration |
| `p_itfHardware` | `ITF_CM_MotorVFD_Hardware` |  | Gets the interface to the hardware |
| `p_itfStatistics` | `ITF_CM_Motor_Base_Statistics` |  | Gets the interface to the Statistics |
| `p_bStaReady` | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is ready or not |
| `p_bStaRunningFwd` | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is moving forward or not |
| `p_bStaRunningRev` | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| `p_bStaStandstill` | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is in standstill or not |
| `p_bAlwManualCtrl` | `bool` | FB_CM_Base | Get 'Allow Manual Control'  status |
| `p_bStaEnable` | `BOOL` | FB_CM_Base | Get 'Enabled'  status |
| `p_eAlarmState` | `E_Alarm_Severity` | FB_CM_Base | Highest active alarm state |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_StartFwd <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/CM_Motor_Base">CM_Motor_Base</a>)</em></strong></summary>

Start moving the motor forward.
Returns TRUE when motor is running forward
</details>
<details>
<summary><strong>m_StartRev <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/CM_Motor_Base">CM_Motor_Base</a>)</em></strong></summary>

Start moving the motor in reverse
Returns TRUE if motor is running in reverse
</details>
<details>
<summary><strong>m_Stop <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/CM_Motor_Base">CM_Motor_Base</a>)</em></strong></summary>

Stop the motor. 
Returns TRUE if motor has stopped.
</details>
<details>
<summary><strong>m_AddHmi <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Base/FB_CM_Base">FB_CM_Base</a>)</em></strong> → <a href="GSBF_Common/POUs/5_Auxiliary/HMI/HMI_Base/_DUTs/ITF_Hmi_Base">ITF_Hmi_Base</a></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT | Hmi interface |
#### Returns
**ITF_Hmi_Base**
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Base/FB_CM_Base">FB_CM_Base</a>)</em></strong></summary>

Main method of the FB
</details>
