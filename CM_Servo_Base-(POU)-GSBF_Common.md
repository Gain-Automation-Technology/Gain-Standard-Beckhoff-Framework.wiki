
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base.TcPOU)

# CM_Servo_Base (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_Servo_Base {
        +m_EmrStop()
        +m_FastTask()
        +m_GearIn()
        +m_GearInDyn()
        +m_GearInDynGearRatio()
        +m_GearInMultiMaster()
        +m_GearOut()
        +m_Halt()
        +m_Home()
        +m_Jog()
        +m_Main()
        +m_MoveAbsolute()
        +m_MoveRelative()
        +m_MoveSuperImposed()
        +m_MoveVelocity()
        +m_PowerOff()
        +m_PowerOn()
        +m_Stop()
        +m_UpdateAxisState()
        +m_AddAddOn() : CM_Encoder_Base
        +m_CalculateBiasOffset() : CM_Encoder_Base
        +m_NCReadParam() : CM_Encoder_Base
        +m_NCWriteBoolParam() : CM_Encoder_Base
        +m_NCWriteParam() : CM_Encoder_Base
        +m_ResetCalibration() : CM_Encoder_Base
        +m_SetHomed() : CM_Encoder_Base
        +m_SetPosition() : CM_Encoder_Base
        +m_setServoCommandError() : CM_Encoder_Base
        +m_WritePositionBias() : CM_Encoder_Base
        +m_AddHmi() : FB_CM_Base
        +p_anActiveCamTables
        +p_astCamtableState
        +p_bStaAxisPowerOn
        +p_bStaInPos
        +p_bStaInPositionTolerance
        +p_bStaInSynchronizedMotion
        +p_bStaReady
        +p_eStaCoupleState
        +p_fStaActTorque
        +p_fStaModuloSetPos
        +p_fStaPosDiff
        +p_fStaReqPosition
        +p_fStaSetAcc
        +p_fStaSetJerk
        +p_fStaSetPos
        +p_fStaSetVelo
        +p_nModuloSetTurns
        +p_bStaHomed : CM_Encoder_Base
        +p_fStaActAcc : CM_Encoder_Base
        +p_fStaActPos : CM_Encoder_Base
        +p_fStaActSpeed : CM_Encoder_Base
        +p_fStaModuloActPos : CM_Encoder_Base
        +p_nStaModuloActTurns : CM_Encoder_Base
        +p_nStaNCErrorCode : CM_Encoder_Base
        +p_pIQAxis : CM_Encoder_Base
        +p_rstAxisParameterSet : CM_Encoder_Base
        +p_rstAxisRef : CM_Encoder_Base
        +p_rstAxisStatus : CM_Encoder_Base
        +p_stNcToPlc : CM_Encoder_Base
        +p_bAlwManualCtrl : FB_CM_Base
        +p_bStaEnable : FB_CM_Base
        +p_eAlarmState : FB_CM_Base
        +p_itfAlarmCollector : FB_CM_Base
        +p_sInstancePath : FB_Base
        +i_bEmrStopOk : BOOL
        +i_fOverride : LREAL
        +i_bDisableForward : BOOL
        +i_bDisableReverse : BOOL
        +i_bDisableAxis : BOOL
        +s_itfMaster1 : ITF_CM_Encoder_Base
        +s_itfMaster2 : ITF_CM_Encoder_Base
        +s_itfMaster3 : ITF_CM_Encoder_Base
        +s_itfMaster4 : ITF_CM_Encoder_Base
        +s_bPowerAxisEnable : BOOL
        +s_bAxisPowerOn : BOOL
        +s_fReqPosition : LREAL
        +s_fbPowerAxis : MC_Power
        +s_fbMoveAbs1 : MC_MoveAbsolute
        +s_fbMoveAbs2 : MC_MoveAbsolute
        +s_fbMoveRelative1 : MC_MoveRelative
        +s_fbMoveRelative2 : MC_MoveRelative
        +s_fbMoveVelocity1 : MC_MoveVelocity
        +s_fbMoveVelocity2 : MC_MoveVelocity
        +s_fbMoveSuperImposed : MC_MoveSuperImposed
        +s_fbJog : MC_Jog
        +s_fbHaltAxis : MC_Halt
        +s_fbStopAxis : MC_Stop
        +s_fbGearIn : MC_GearIn
        +s_fbGearInDyn : MC_GearInDyn
        +s_fbGearInMultiMaster : MC_GearInMultiMaster
        +s_fbGearOut : MC_GearOut
        +s_fbSoEResetDrive : FB_SoEReset
        +s_itfConfigServo_Base : ITF_CM_Servo_Base_Config
        +s_fbConfigServo_Base : FB_CM_Servo_Base_Config
        +s_itfStatisticsServo_Base : ITF_CM_Base_Statistics
        +s_fbStatisticsServo_Base : FB_CM_Base_Statistics
        +s_itfAlarmsServo_Base : ITF_CM_Servo_Base_Alarms
        +s_fbAlarmsServo_Base : FB_CM_Servo_Base_Alarms
        +s_bIgnoreAtPos : BOOL
    }

    class CM_Encoder_Base {
    }

    CM_Servo_Base --|> CM_Encoder_Base : extends

    class ITF_CM_Servo_Base {
        <<interface>>
    }

    CM_Servo_Base ..|> ITF_CM_Servo_Base : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bDisableAxis | Input | BOOL | CM_Servo_Base | Used for external disableling of axis |
| i_bDisableForward | Input | BOOL | CM_Servo_Base | Forward disabled |
| i_bDisableReverse | Input | BOOL | CM_Servo_Base | Reverse disabled |
| i_bEmrStopOk | Input | BOOL | CM_Servo_Base | Emergency stop OK |
| i_fOverride | Input | LREAL | CM_Servo_Base | Override % for movement |
| [m_AddAddOn](ITF_CM_ServoAddOn-%28ITF%29-GSBF_Common) | Method | ITF_CM_ServoAddOn | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Add AddOn (I_CM_ServoAddOn) |
| [m_AddHmi](ITF_Hmi_Base-%28ITF%29-GSBF_Common) | Method | ITF_Hmi_Base | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Method to add HMI. Returns TRUE if HMI is added. |
| m_CalculateBiasOffset | Method | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Calibrate the axis  Returns TRUE when calculation is ready. |
| m_EmrStop | Method |  | CM_Servo_Base | Emergency Stop, stop the axis. Uses the Beckhoff library function MC_Stop Returns TRUE if axis is stopped. |
| m_FastTask | Method |  | CM_Servo_Base | Call all the fast task function blocks inside this method. Returns TRUE when METHOD is called |
| m_GearIn | Method |  | CM_Servo_Base | Activates a linear master-slave coupling (gear coupling). The gear ratio is fixed.  Uses the Beckhoff library function MC_GearIn  Returns TRUE if coupling was succesful |
| m_GearInDyn | Method |  | CM_Servo_Base | Activates a linear master-slave coupling (gear coupling). The gear ratio can be adjusted dynamically. Uses the Beckhoff library function MC_GearInDyn  Returns TRUE if coupling was succesful |
| m_GearInDynGearRatio | Method |  | CM_Servo_Base | Set new gear ratio.  Uses the Beckhoff library function MC_GearInDyn  Returns TRUE if gear ratio was set successfully |
| m_GearInMultiMaster | Method |  | CM_Servo_Base | Activates a linear master-slave coupling (gear coupling) for up to four different master axes. The gear ratio can be adjusted dynamically.  Uses the Beckhoff library function MC_GearInMultiMaster  Returns TRUE if coupling was succesful |
| m_GearOut | Method |  | CM_Servo_Base | Deactivates a master-slave coupling.  Uses the Beckhoff library function MC_GearOut  Returns TRUE if axis was successfully uncoupled. |
| m_Halt | Method |  | CM_Servo_Base | Stops an axis with a defined braking ramp.  Uses the Beckhoff library function MC_Halt  Returns TRUE if axis is stopped. |
| m_Home | Method |  | CM_Servo_Base | Move/Home to the reference position.  Uses the Beckhoff library function MC_Home. Do a reference run by using the Beckhoff library function MC_Home.  Returns TRUE if servo is referenced AND ready to move. |
| m_Jog | Method |  | CM_Servo_Base | The command is executed with rising edge, and the axis is moved in positive direction of travel.  Depending on the operation mode (see mode), the axis moves as long as the signal remains TRUE,  or it stops automatically after a specified distance. During the motion no further signal edges are accepted  (this includes the JogBackwards input). If signal edges occur simultaneously at the JogForward and JogBackwards inputs,  JogForward has priority. |
| m_Main | Method |  | CM_Servo_Base | Main method of the Control Module |
| m_MoveAbsolute | Method |  | CM_Servo_Base | Start absolute movement. Give acceleration, deceleration, jerk, speed and position as input. Uses the Beckhoff library function MC_MoveAbsolute   Returns TRUE when movement is started |
| m_MoveRelative | Method |  | CM_Servo_Base | Start relative movement. Give acceleration, deceleration, jerk, speed and position as input. Uses the Beckhoff library function MC_MoveRelative    Returns TRUE when movement is started |
| m_MoveSuperImposed | Method |  | CM_Servo_Base | Starts a relative superimposed movement while the axis is already moving.  Uses the Beckhoff library function MC_MoveSuperImposed  Returns TRUE if superimposed movement was succesfully completed. |
| m_MoveVelocity | Method |  | CM_Servo_Base | Start forwards movement. Give acceleration, deceleration, jerk, and speed as input. Uses the Beckhoff library function MC_MoveVelocity   Returns TRUE when the action is started. |
| m_NCReadParam | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Reads the parameter indicated by the parameter number. Uses the Beckhoff library function MC_ReadParameter Returns TRUE when parameter is read. |
| m_NCWriteBoolParam | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Writes the value given as input to the BOOL-parameter indicated by the parameter number. Uses the Beckhoff library function MC_WriteBoolParameter Returns TRUE when BOOL parameter is written. |
| m_NCWriteParam | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Writes the value given as input to the parameter indicated by the parameter number. Uses the Beckhoff library function MC_WriteParameter Returns TRUE when parameter is written. |
| m_PowerOff | Method |  | CM_Servo_Base | Power off Axis.  Uses the Beckhoff library function MC_Power Returns TRUE if servo is disabled/not ready to move. |
| m_PowerOn | Method |  | CM_Servo_Base | Power on Axis.  Uses the Beckhoff library function MC_Power Returns TRUE if servo is enabled/ready to move |
| m_ResetCalibration | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Reset the reference without performing any motion or changing the position. Uses the Beckhoff library function MC_Home Returns TRUE when calibration/reference is reset. |
| m_SetHomed | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Set the reference without performing any motion or changing position. Uses the Beckhoff library function MC_Home  Returns TRUE if reference is set. |
| m_SetPosition | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Set the actual Position with i_fPosition. Uses the Beckhoff library function MC_SetPosition Returns TRUE if actual position is set with i_fPosition |
| m_Stop | Method |  | CM_Servo_Base | Stops an axis with a defined braking ramp and locks it against other motion commands. Uses the Beckhoff library function MC_Stop    Returns TRUE if axis has stopped. |
| m_UpdateAxisState | Method |  | CM_Servo_Base | Update the axis state. |
| m_WritePositionBias | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Write position bias.  Uses the Beckhoff library function MC_Home. Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.  Returns TRUE if servo is referenced AND ready to move. |
| m_setServoCommandError | Method |  | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Set servo command error |
| p_anActiveCamTables | Property | ARRAY [0..7] OF UINT | CM_Servo_Base | // Active cam tables |
| p_astCamtableState | Property | ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE | CM_Servo_Base | Couple state of each active cam table |
| p_bAlwManualCtrl | Property | bool | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Allow Manual Control'  status |
| p_bStaAxisPowerOn | Property | BOOL | CM_Servo_Base | Get the status of the Axis. TRUE = enabled, FALSE = disabled. |
| p_bStaEnable | Property | BOOL | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Enabled'  status |
| p_bStaHomed | Property | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| p_bStaInPos | Property | BOOL | CM_Servo_Base | Get the status of the position of the axis. TRUE = in position, FALSE = not in position. |
| p_bStaInPositionTolerance | Property | BOOL | CM_Servo_Base | Get the status of the position of the axis with tolerance. TRUE = in position, FALSE = not in position. |
| p_bStaInSynchronizedMotion | Property | BOOL | CM_Servo_Base | Get the status of servo is synchronised and moves synchronously |
| p_bStaReady | Property | BOOL | CM_Servo_Base | Get status servo is ready to move |
| [p_eAlarmState](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Property | E_Alarm_Severity | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Highest active alarm state |
| [p_eStaCoupleState](E_CM_Servo_CoupleState-%28DUT%29-GSBF_Common) | Property | E_CM_Servo_CoupleState | CM_Servo_Base | Get couple state |
| p_fStaActAcc | Property | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get actual acceleration |
| p_fStaActPos | Property | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get actual position |
| p_fStaActSpeed | Property | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get actual velocity |
| p_fStaActTorque | Property | LREAL | CM_Servo_Base | Get fActualTorque |
| p_fStaModuloActPos | Property | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get actual position modulo |
| p_fStaModuloSetPos | Property | LREAL | CM_Servo_Base | Get the commanded position modulo |
| p_fStaPosDiff | Property | LREAL | CM_Servo_Base | Get actual lag distance |
| p_fStaReqPosition | Property | LREAL | CM_Servo_Base | Requested position at the start of a command |
| p_fStaSetAcc | Property | LREAL | CM_Servo_Base | Get commanded Acceleration |
| p_fStaSetJerk | Property | LREAL | CM_Servo_Base | Get commanded position |
| p_fStaSetPos | Property | LREAL | CM_Servo_Base | Get commanded position |
| p_fStaSetVelo | Property | LREAL | CM_Servo_Base | Get the commanded speed |
| [p_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Property | ITF_AlarmCollector | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Status of the Alarm Collector |
| p_nModuloSetTurns | Property | DINT | CM_Servo_Base | Get commanded turns modulo |
| p_nStaModuloActTurns | Property | DINT | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get turns modulo |
| p_nStaNCErrorCode | Property | UDINT | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get s_nNCError |
| p_pIQAxis | Property | POINTER TO AXIS_REF | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) |  |
| p_rstAxisParameterSet | Property | REFERENCE TO ST_AxisParameterSet | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get reference of s_stParameterSet |
| p_rstAxisRef | Property | REFERENCE TO AXIS_REF | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get reference of IQ_Axis |
| p_rstAxisStatus | Property | REFERENCE TO ST_AxisStatus | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get reference of IQ_Axis.Status |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_stNcToPlc | Property | NCTOPLC_AXIS_REF | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get values of NCTOPLC |

## Relationships

### Inheritance/Extension

- Extends: [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bEmrStopOk` | `BOOL` | Emergency stop OK |
| `i_fOverride` | `LREAL` | Override % for movement |
| `i_bDisableForward` | `BOOL` | Forward disabled |
| `i_bDisableReverse` | `BOOL` | Reverse disabled |
| `i_bDisableAxis` | `BOOL` | Used for external disableling of axis |



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfMaster1` | [ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-%28ITF%29-GSBF_Common) | Interfaces to master axis |
| `s_itfMaster2` | [ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-%28ITF%29-GSBF_Common) |  |
| `s_itfMaster3` | [ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-%28ITF%29-GSBF_Common) |  |
| `s_itfMaster4` | [ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-%28ITF%29-GSBF_Common) |  |
| `s_bPowerAxisEnable` | `BOOL` | Input bit |
| `s_bAxisPowerOn` | `BOOL` | auxiliary bit: Axis enable cmd |
| `s_fReqPosition` | `LREAL` | Requested position at the start of a command |
| `s_fbPowerAxis` | `MC_Power` |  |
| `s_fbMoveAbs1` | `MC_MoveAbsolute` |  |
| `s_fbMoveAbs2` | `MC_MoveAbsolute` |  |
| `s_fbMoveRelative1` | `MC_MoveRelative` |  |
| `s_fbMoveRelative2` | `MC_MoveRelative` |  |
| `s_fbMoveVelocity1` | `MC_MoveVelocity` |  |
| `s_fbMoveVelocity2` | `MC_MoveVelocity` |  |
| `s_fbMoveSuperImposed` | `MC_MoveSuperImposed` |  |
| `s_fbJog` | `MC_Jog` |  |
| `s_fbHaltAxis` | `MC_Halt` |  |
| `s_fbStopAxis` | `MC_Stop` |  |
| `s_fbGearIn` | `MC_GearIn` |  |
| `s_fbGearInDyn` | `MC_GearInDyn` |  |
| `s_fbGearInMultiMaster` | `MC_GearInMultiMaster` |  |
| `s_fbGearOut` | `MC_GearOut` |  |
| `s_fbSoEResetDrive` | `FB_SoEReset` |  |
| `s_itfConfigServo_Base` | [ITF_CM_Servo_Base_Config](ITF_CM_Servo_Base_Config-%28ITF%29-GSBF_Common) | Configuration struct as an interface |
| `s_fbConfigServo_Base` | [FB_CM_Servo_Base_Config](FB_CM_Servo_Base_Config-%28POU%29-GSBF_Common) |  |
| `s_itfStatisticsServo_Base` | [ITF_CM_Base_Statistics](ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common) | Statistics |
| `s_fbStatisticsServo_Base` | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GSBF_Common) |  |
| `s_itfAlarmsServo_Base` | [ITF_CM_Servo_Base_Alarms](ITF_CM_Servo_Base_Alarms-%28ITF%29-GSBF_Common) |  |
| `s_fbAlarmsServo_Base` | [FB_CM_Servo_Base_Alarms](FB_CM_Servo_Base_Alarms-%28POU%29-GSBF_Common) |  |
| `s_bIgnoreAtPos` | `BOOL` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_anActiveCamTables` | `ARRAY [0..7] OF UINT` | CM_Servo_Base | // Active cam tables |
| `p_astCamtableState` | `ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE` | CM_Servo_Base | Couple state of each active cam table |
| `p_bStaAxisPowerOn` | `BOOL` | CM_Servo_Base | Get the status of the Axis. TRUE = enabled, FALSE = disabled. |
| `p_bStaInPos` | `BOOL` | CM_Servo_Base | Get the status of the position of the axis. TRUE = in position, FALSE = not in position. |
| `p_bStaInPositionTolerance` | `BOOL` | CM_Servo_Base | Get the status of the position of the axis with tolerance. TRUE = in position, FALSE = not in position. |
| `p_bStaInSynchronizedMotion` | `BOOL` | CM_Servo_Base | Get the status of servo is synchronised and moves synchronously |
| `p_bStaReady` | `BOOL` | CM_Servo_Base | Get status servo is ready to move |
| `p_eStaCoupleState` | `E_CM_Servo_CoupleState` | CM_Servo_Base | Get couple state |
| `p_fStaActTorque` | `LREAL` | CM_Servo_Base | Get fActualTorque |
| `p_fStaModuloSetPos` | `LREAL` | CM_Servo_Base | Get the commanded position modulo |
| `p_fStaPosDiff` | `LREAL` | CM_Servo_Base | Get actual lag distance |
| `p_fStaReqPosition` | `LREAL` | CM_Servo_Base | Requested position at the start of a command |
| `p_fStaSetAcc` | `LREAL` | CM_Servo_Base | Get commanded Acceleration |
| `p_fStaSetJerk` | `LREAL` | CM_Servo_Base | Get commanded position |
| `p_fStaSetPos` | `LREAL` | CM_Servo_Base | Get commanded position |
| `p_fStaSetVelo` | `LREAL` | CM_Servo_Base | Get the commanded speed |
| `p_nModuloSetTurns` | `DINT` | CM_Servo_Base | Get commanded turns modulo |
| `p_bStaHomed` | `BOOL` | CM_Encoder_Base | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| `p_fStaActAcc` | `LREAL` | CM_Encoder_Base | Get actual acceleration |
| `p_fStaActPos` | `LREAL` | CM_Encoder_Base | Get actual position |
| `p_fStaActSpeed` | `LREAL` | CM_Encoder_Base | Get actual velocity |
| `p_fStaModuloActPos` | `LREAL` | CM_Encoder_Base | Get actual position modulo |
| `p_nStaModuloActTurns` | `DINT` | CM_Encoder_Base | Get turns modulo |
| `p_nStaNCErrorCode` | `UDINT` | CM_Encoder_Base | Get s_nNCError |
| `p_pIQAxis` | `POINTER TO AXIS_REF` | CM_Encoder_Base |  |
| `p_rstAxisParameterSet` | `REFERENCE TO ST_AxisParameterSet` | CM_Encoder_Base | Get reference of s_stParameterSet |
| `p_rstAxisRef` | `REFERENCE TO AXIS_REF` | CM_Encoder_Base | Get reference of IQ_Axis |
| `p_rstAxisStatus` | `REFERENCE TO ST_AxisStatus` | CM_Encoder_Base | Get reference of IQ_Axis.Status |
| `p_stNcToPlc` | `NCTOPLC_AXIS_REF` | CM_Encoder_Base | Get values of NCTOPLC |
| `p_bAlwManualCtrl` | `bool` | FB_CM_Base | Get 'Allow Manual Control'  status |
| `p_bStaEnable` | `BOOL` | FB_CM_Base | Get 'Enabled'  status |
| `p_eAlarmState` | `E_Alarm_Severity` | FB_CM_Base | Highest active alarm state |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_EmrStop</strong></summary>

Emergency Stop, stop the axis.
Uses the Beckhoff library function MC_Stop
Returns TRUE if axis is stopped.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_FastTask</strong></summary>

Call all the fast task function blocks inside this method.
Returns TRUE when METHOD is called
</details>
<details>
<summary><strong>m_GearIn</strong></summary>

Activates a linear master-slave coupling (gear coupling). The gear ratio is fixed. 
Uses the Beckhoff library function MC_GearIn 
Returns TRUE if coupling was succesful
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fSlaveScale` | `LREAL` | INPUT |  |
| `i_fMasterScale` | `LREAL` | INPUT |  |
| `i_itfMaster` | `ITF_CM_Encoder_Base` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_GearInDyn</strong></summary>

Activates a linear master-slave coupling (gear coupling). The gear ratio can be adjusted dynamically.
Uses the Beckhoff library function MC_GearInDyn 
Returns TRUE if coupling was succesful
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fGearRatio` | `LREAL` | INPUT |  |
| `i_itfMaster` | `ITF_CM_Encoder_Base` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_GearInDynGearRatio</strong></summary>

Set new gear ratio. 
Uses the Beckhoff library function MC_GearInDyn 
Returns TRUE if gear ratio was set successfully
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fGearRatio` | `LREAL` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_GearInMultiMaster</strong></summary>

Activates a linear master-slave coupling (gear coupling) for up to four different master axes. The gear ratio can be adjusted dynamically. 
Uses the Beckhoff library function MC_GearInMultiMaster 
Returns TRUE if coupling was succesful
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fGearRatio1` | `LREAL` | INPUT |  |
| `i_fGearRatio2` | `LREAL` | INPUT |  |
| `i_fGearRatio3` | `LREAL` | INPUT |  |
| `i_fGearRatio4` | `LREAL` | INPUT |  |
| `i_itfMaster1` | `ITF_CM_Encoder_Base` | INPUT |  |
| `i_itfMaster2` | `ITF_CM_Encoder_Base` | INPUT |  |
| `i_itfMaster3` | `ITF_CM_Encoder_Base` | INPUT |  |
| `i_itfMaster4` | `ITF_CM_Encoder_Base` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_GearOut</strong></summary>

Deactivates a master-slave coupling. 
Uses the Beckhoff library function MC_GearOut 
Returns TRUE if axis was successfully uncoupled.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_Halt</strong></summary>

Stops an axis with a defined braking ramp. 
Uses the Beckhoff library function MC_Halt 
Returns TRUE if axis is stopped.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_eBufferMode` | `MC_BufferMode` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_Home</strong></summary>

Move/Home to the reference position. 
Uses the Beckhoff library function MC_Home.
Do a reference run by using the Beckhoff library function MC_Home.

Returns TRUE if servo is referenced AND ready to move.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_bForceReference` | `BOOL` | INPUT |  |
| `i_eHomingMode` | `MC_HomingMode` | INPUT |  |
| `i_eBufferMode` | `MC_BufferMode` | INPUT |  |
| `i_fPosition` | `LREAL` | INPUT |  |
| `i_stOptions` | `ST_HomingOptions` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_Jog</strong></summary>

The command is executed with rising edge, and the axis is moved in positive direction of travel. 
Depending on the operation mode (see mode), the axis moves as long as the signal remains TRUE, 
or it stops automatically after a specified distance. During the motion no further signal edges are accepted 
(this includes the JogBackwards input). If signal edges occur simultaneously at the JogForward and JogBackwards inputs, 
JogForward has priority.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bJogForward` | `BOOL` | INPUT |  |
| `i_bJogBackwards` | `BOOL` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fVelocity` | `LREAL` | INPUT |  |
| `i_fPosition` | `LREAL` | INPUT |  |
| `i_eMode` | `E_JogMode` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the Control Module
</details>
<details>
<summary><strong>m_MoveAbsolute</strong></summary>

Start absolute movement. Give acceleration, deceleration, jerk, speed and position as input.
Uses the Beckhoff library function MC_MoveAbsolute  
Returns TRUE when movement is started
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fSpeed` | `LREAL` | INPUT |  |
| `i_fPosition` | `LREAL` | INPUT |  |
| `i_eBufferMode` | `MC_BufferMode` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_MoveRelative</strong></summary>

Start relative movement. Give acceleration, deceleration, jerk, speed and position as input.
Uses the Beckhoff library function MC_MoveRelative   
Returns TRUE when movement is started
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fSpeed` | `LREAL` | INPUT |  |
| `i_fPosition` | `LREAL` | INPUT |  |
| `i_eBufferMode` | `MC_BufferMode` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_MoveSuperImposed</strong></summary>

Starts a relative superimposed movement while the axis is already moving. 
Uses the Beckhoff library function MC_MoveSuperImposed 
Returns TRUE if superimposed movement was succesfully completed.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_eMode` | `E_SuperpositionMode` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fVelocityDiff` | `LREAL` | INPUT |  |
| `i_fVelocityProcess` | `LREAL` | INPUT |  |
| `i_fDistance` | `LREAL` | INPUT |  |
| `i_fLength` | `LREAL` | INPUT |  |
| `i_eAbortOption` | `E_SuperpositionAbortOption` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_MoveVelocity</strong></summary>

Start forwards movement. Give acceleration, deceleration, jerk, and speed as input.
Uses the Beckhoff library function MC_MoveVelocity  
Returns TRUE when the action is started.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fSpeed` | `LREAL` | INPUT |  |
| `i_eDirection` | `MC_Direction` | INPUT |  |
| `i_eBufferMode` | `MC_BufferMode` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_PowerOff</strong></summary>

Power off Axis. 
Uses the Beckhoff library function MC_Power
Returns TRUE if servo is disabled/not ready to move.
</details>
<details>
<summary><strong>m_PowerOn</strong></summary>

Power on Axis. 
Uses the Beckhoff library function MC_Power
Returns TRUE if servo is enabled/ready to move
</details>
<details>
<summary><strong>m_Stop</strong></summary>

Stops an axis with a defined braking ramp and locks it against other motion commands.
Uses the Beckhoff library function MC_Stop   
Returns TRUE if axis has stopped.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_UpdateAxisState</strong></summary>

Update the axis state.
</details>
<details>
<summary><strong>m_AddAddOn <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → <a href="ITF_CM_ServoAddOn-%28ITF%29-GSBF_Common">ITF_CM_ServoAddOn</a></summary>

Add AddOn (I_CM_ServoAddOn)
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | `ITF_CM_ServoAddOn` | INPUT |  |
#### Returns
**ITF_CM_ServoAddOn**
</details>
<details>
<summary><strong>m_CalculateBiasOffset <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → LREAL</summary>

Calibrate the axis 
Returns TRUE when calculation is ready.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `q_fStaBiasOffset` | `LREAL` | OUTPUT |  |
#### Returns
**LREAL**
</details>
<details>
<summary><strong>m_NCReadParam <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Reads the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_ReadParameter
Returns TRUE when parameter is read.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `q_fValue` | `LREAL` | OUTPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_NCWriteBoolParam <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Writes the value given as input to the BOOL-parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteBoolParameter
Returns TRUE when BOOL parameter is written.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `i_bParaBoolValue` | `BOOL` | INPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_NCWriteParam <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Writes the value given as input to the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteParameter
Returns TRUE when parameter is written.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `i_nParaLRealValue` | `LREAL` | INPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ResetCalibration <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Reset the reference without performing any motion or changing the position.
Uses the Beckhoff library function MC_Home
Returns TRUE when calibration/reference is reset.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_SetHomed <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Set the reference without performing any motion or changing position.
Uses the Beckhoff library function MC_Home
 Returns TRUE if reference is set.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_SetPosition <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Set the actual Position with i_fPosition.
Uses the Beckhoff library function MC_SetPosition
Returns TRUE if actual position is set with i_fPosition
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fPosition` | `LREAL` | INPUT |  |
| `i_bMode` | `BOOL` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_setServoCommandError <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong></summary>

Set servo command error
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sMessage` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_WritePositionBias <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Write position bias. 
Uses the Beckhoff library function MC_Home.
Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.

Returns TRUE if servo is referenced AND ready to move.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_bForceReference` | `BOOL` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_AddHmi <em>(inherited from <a href="FB_CM_Base-%28POU%29-GSBF_Common">FB_CM_Base</a>)</em></strong> → <a href="ITF_Hmi_Base-%28ITF%29-GSBF_Common">ITF_Hmi_Base</a></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT |  |
#### Returns
**ITF_Hmi_Base**
</details>
