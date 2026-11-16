
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/CM_MotorDol_AF.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/CM_MotorDol_AF.TcPOU)


# CM_MotorDol_AF (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

CM_MotorDol_AF is used for controlling Direct On Line (DOL) motors with analog position feedback.<br>This control module needs as input the configuration (ST_CM_MotorDol_AF_Config) of the motor with analog feedback.<br>In this configuration the configuration for the motor itself can be set (ST_CM_MotorDol_Config), analog input configuration, etc.<br>The control module gives as output whether the motor is in position or not and the position itself.<br>This control module also gives the possibility to move the motor to a specific position.

## Class Diagram
```mermaid
classDiagram
    class CM_MotorDol_AF {
        +i_stConfig_AF : ST_CM_MotorDol_AF_Config
        +i_bReqEnable : BOOL [FB_CM_Base]
        +i_bReqReset : BOOL [FB_CM_Base]
        +i_bReqSimulation : BOOL [FB_CM_Base]
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_CM_Base]
        +q_bStaInPosition : BOOL
        +q_fStaPosition : LREAL
        +p_bStaInPosition : BOOL
        +p_fStaPosition : LREAL
        +p_rstConfigAF : REFERENCE TO ST_CM_MotorDol_AF_Config
        +p_itfAlarms : ITF_CM_MotorDol_Alarms [CM_MotorDol]
        +p_itfConfig : ITF_CM_MotorDol_Config [CM_MotorDol]
        +p_itfHardware : ITF_CM_MotorDol_Hardware [CM_MotorDol]
        +p_itfStatistics : ITF_CM_Motor_Base_Statistics [CM_MotorDol]
        +p_bStaReady : BOOL [CM_Motor_Base]
        +p_bStaRunningFwd : BOOL [CM_Motor_Base]
        +p_bStaRunningRev : BOOL [CM_Motor_Base]
        +p_bStaStandstill : BOOL [CM_Motor_Base]
        +p_aitfAddOns : ARRAY[1..10] OF ITF_CM_AddOn [FB_CM_Base]
        +p_bReqEnable : BOOL [FB_CM_Base]
        +p_bReqReset : BOOL [FB_CM_Base]
        +p_bReqSimulation : BOOL [FB_CM_Base]
        +p_eAlarmState : E_Alarm_Severity [FB_CM_Base]
        +p_itfAlarmCollector : ITF_AlarmCollector [FB_CM_Base]
        +p_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_CM_Base]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
        +m_MoveToPosition()
        +m_SetPosition()
        +m_Stop()
        +m_StartFwd() [CM_Motor_Base]
        +m_StartRev() [CM_Motor_Base]
        +m_AddAddOn() : ITF_CM_AddOn [FB_CM_Base]
    }

    class CM_MotorDol {
    }

    CM_MotorDol_AF --|> CM_MotorDol : extends

    class ITF_CM_MotorDol_AF {
        <<interface>>
    }

    CM_MotorDol_AF ..|> ITF_CM_MotorDol_AF : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_stConfig_AF` | `ST_CM_MotorDol_AF_Config` |  | Configuration |
| `i_bReqEnable` | `BOOL` | FB_CM_Base | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` | `BOOL` | FB_CM_Base | Request reset of all alarms. |
| `i_bReqSimulation` | `BOOL` | FB_CM_Base | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | FB_CM_Base | Interface of the parent alarm collector |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bStaInPosition` | `BOOL` |  | Motor is in position (and standing still) |
| `q_fStaPosition` | `LREAL` |  | Motor position |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaInPosition` | `BOOL` |  | Property that returns BOOLEAN whether the motor is in position or not |
| `p_fStaPosition` | `LREAL` |  | Property that returns LREAL with the position of the motor |
| `p_rstConfigAF` | `REFERENCE TO ST_CM_MotorDol_AF_Config` |  | Property that returns reference to the motors configuration (ST_CM_MotorDol_AF_Config) |
| `p_itfAlarms` | `ITF_CM_MotorDol_Alarms` | CM_MotorDol | Gets the interface to the alarms |
| `p_itfConfig` | `ITF_CM_MotorDol_Config` | CM_MotorDol | Gets the interface to the configuration |
| `p_itfHardware` | `ITF_CM_MotorDol_Hardware` | CM_MotorDol | Gets the interface to the hardware |
| `p_itfStatistics` | `ITF_CM_Motor_Base_Statistics` | CM_MotorDol | Gets the interface to the Statistics |
| `p_bStaReady` | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is ready or not |
| `p_bStaRunningFwd` | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is moving forward or not |
| `p_bStaRunningRev` | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| `p_bStaStandstill` | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is in standstill or not |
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
<summary><strong>m_Main</strong></summary>

Main method of the Control Module
</details>
<details>
<summary><strong>m_MoveToPosition</strong></summary>

Move the motor to a specific position <br>Returns TRUE if motor is in requested position
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fPosition` | `LREAL` | INPUT | New end position |
</details>
<details>
<summary><strong>m_SetPosition</strong></summary>

Set the actual position of the motor.<br>Formula: fOffset = Actual hardware position - i_fActPosition <br>Returns TRUE if offset is written to the configuration struct.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fActPosition` | `LREAL` | INPUT | Wanted actual position |
</details>
<details>
<summary><strong>m_Stop</strong></summary>

Stop the motor.<br>Returns TRUE if motor has stopped.
</details>
<details>
<summary><strong>m_StartFwd <em>(inherited from <a href="CM_Motor_Base-%28POU%29-GSBF_Common">CM_Motor_Base</a>)</em></strong></summary>

Start moving the motor forward.<br>Returns TRUE when motor is running forward
</details>
<details>
<summary><strong>m_StartRev <em>(inherited from <a href="CM_Motor_Base-%28POU%29-GSBF_Common">CM_Motor_Base</a>)</em></strong></summary>

Start moving the motor in reverse<br>Returns TRUE if motor is running in reverse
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
