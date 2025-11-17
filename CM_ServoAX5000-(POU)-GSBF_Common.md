
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/CM_ServoAX5000.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/CM_ServoAX5000.TcPOU)

# CM_ServoAX5000 (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_ServoAX5000 {
        +m_BrakeLock()
        +m_BrakeUnLock()
        +m_Home()
        +m_Main()
        +m_EmrStop() : CM_Servo_Base
        +m_FastTask() : CM_Servo_Base
        +m_GearIn() : CM_Servo_Base
        +m_GearInDyn() : CM_Servo_Base
        +m_GearInDynGearRatio() : CM_Servo_Base
        +m_GearInMultiMaster() : CM_Servo_Base
        +m_GearOut() : CM_Servo_Base
        +m_Halt() : CM_Servo_Base
        +m_Jog() : CM_Servo_Base
        +m_MoveAbsolute() : CM_Servo_Base
        +m_MoveRelative() : CM_Servo_Base
        +m_MoveSuperImposed() : CM_Servo_Base
        +m_MoveVelocity() : CM_Servo_Base
        +m_PowerOff() : CM_Servo_Base
        +m_PowerOn() : CM_Servo_Base
        +m_Stop() : CM_Servo_Base
        +m_UpdateAxisState() : CM_Servo_Base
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
        +p_bStaBrakeUnlocked
        +p_fStaActTorque
        +p_itfAlarms
        +p_itfConfig
        +p_itfHardware
        +p_itfStaReferenceSensor
        +p_itfStatistics
        +p_nStaDriveErrorCode
        +p_anActiveCamTables : CM_Servo_Base
        +p_astCamtableState : CM_Servo_Base
        +p_bStaAxisPowerOn : CM_Servo_Base
        +p_bStaInPos : CM_Servo_Base
        +p_bStaInPositionTolerance : CM_Servo_Base
        +p_bStaInSynchronizedMotion : CM_Servo_Base
        +p_bStaReady : CM_Servo_Base
        +p_eStaCoupleState : CM_Servo_Base
        +p_fStaModuloSetPos : CM_Servo_Base
        +p_fStaPosDiff : CM_Servo_Base
        +p_fStaReqPosition : CM_Servo_Base
        +p_fStaSetAcc : CM_Servo_Base
        +p_fStaSetJerk : CM_Servo_Base
        +p_fStaSetPos : CM_Servo_Base
        +p_fStaSetVelo : CM_Servo_Base
        +p_nModuloSetTurns : CM_Servo_Base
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
        +i_bExtReferenceSignal : BOOL
        +s_itfConfig : ITF_CM_ServoAX5000_Config
        +s_fbConfig : FB_CM_ServoAX5000_Config
        +s_itfStatistics : ITF_CM_Base_Statistics
        +s_fbStatistics : FB_CM_Base_Statistics
        +s_itfAlarms : ITF_CM_ServoAX5000_Alarms
        +s_fbAlarms : FB_CM_ServoAX5000_Alarms
        +s_fbHardware : FB_CM_ServoAX5000_Hardware
        +s_bForceLockBrake : BOOL
        +s_bForceUnLockBrake : BOOL
        +s_bExecuteBrakeRelease : BOOL
    }

    class CM_Servo_Base {
    }

    CM_ServoAX5000 --|> CM_Servo_Base : extends

    class ITF_CM_ServoAX5000 {
        <<interface>>
    }

    CM_ServoAX5000 ..|> ITF_CM_ServoAX5000 : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bExtReferenceSignal | Input | BOOL | CM_ServoAX5000 | External reference signal for custom reference methodes |
| [m_AddAddOn](ITF_CM_ServoAddOn-%28ITF%29-GSBF_Common) | Method | ITF_CM_ServoAddOn | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Add AddOn (I_CM_ServoAddOn) |
| [m_AddHmi](ITF_Hmi_Base-%28ITF%29-GSBF_Common) | Method | ITF_Hmi_Base | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Method to add HMI. Returns TRUE if HMI is added. |
| m_BrakeLock | Method |  | CM_ServoAX5000 | Locks the brake of the servo. |
| m_BrakeUnLock | Method |  | CM_ServoAX5000 | Unlocks the brake of the servo. |
| m_CalculateBiasOffset | Method | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Calibrate the axis  Returns TRUE when calculation is ready. |
| m_EmrStop | Method | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Emergency Stop, stop the axis. Uses the Beckhoff library function MC_Stop Returns TRUE if axis is stopped. |
| m_FastTask | Method | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Call all the fast task function blocks inside this method. Returns TRUE when METHOD is called |
| m_GearIn | Method | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Activates a linear master-slave coupling (gear coupling). The gear ratio is fixed.  Uses the Beckhoff library function MC_GearIn  Returns TRUE if coupling was succesful |
| m_GearInDyn | Method | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Activates a linear master-slave coupling (gear coupling). The gear ratio can be adjusted dynamically. Uses the Beckhoff library function MC_GearInDyn  Returns TRUE if coupling was succesful |
| m_GearInDynGearRatio | Method | LREAL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Set new gear ratio.  Uses the Beckhoff library function MC_GearInDyn  Returns TRUE if gear ratio was set successfully |
| m_GearInMultiMaster | Method | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Activates a linear master-slave coupling (gear coupling) for up to four different master axes. The gear ratio can be adjusted dynamically.  Uses the Beckhoff library function MC_GearInMultiMaster  Returns TRUE if coupling was succesful |
| m_GearOut | Method | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Deactivates a master-slave coupling.  Uses the Beckhoff library function MC_GearOut  Returns TRUE if axis was successfully uncoupled. |
| m_Halt | Method | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Stops an axis with a defined braking ramp.  Uses the Beckhoff library function MC_Halt  Returns TRUE if axis is stopped. |
| m_Home | Method |  | CM_ServoAX5000 | Move/Home to the reference position.  Uses the Beckhoff library function MC_Home. Do a reference run by using the Beckhoff library function MC_Home.  Returns TRUE if servo is referenced AND ready to move. |
| m_Jog | Method | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | The command is executed with rising edge, and the axis is moved in positive direction of travel.  Depending on the operation mode (see mode), the axis moves as long as the signal remains TRUE,  or it stops automatically after a specified distance. During the motion no further signal edges are accepted  (this includes the JogBackwards input). If signal edges occur simultaneously at the JogForward and JogBackwards inputs,  JogForward has priority. |
| m_Main | Method |  | CM_ServoAX5000 | Main method of the Control Module |
| m_MoveAbsolute | Method | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Start absolute movement. Give acceleration, deceleration, jerk, speed and position as input. Uses the Beckhoff library function MC_MoveAbsolute   Returns TRUE when movement is started |
| m_MoveRelative | Method | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Start relative movement. Give acceleration, deceleration, jerk, speed and position as input. Uses the Beckhoff library function MC_MoveRelative    Returns TRUE when movement is started |
| m_MoveSuperImposed | Method | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Starts a relative superimposed movement while the axis is already moving.  Uses the Beckhoff library function MC_MoveSuperImposed  Returns TRUE if superimposed movement was succesfully completed. |
| m_MoveVelocity | Method | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Start forwards movement. Give acceleration, deceleration, jerk, and speed as input. Uses the Beckhoff library function MC_MoveVelocity   Returns TRUE when the action is started. |
| m_NCReadParam | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Reads the parameter indicated by the parameter number. Uses the Beckhoff library function MC_ReadParameter Returns TRUE when parameter is read. |
| m_NCWriteBoolParam | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Writes the value given as input to the BOOL-parameter indicated by the parameter number. Uses the Beckhoff library function MC_WriteBoolParameter Returns TRUE when BOOL parameter is written. |
| m_NCWriteParam | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Writes the value given as input to the parameter indicated by the parameter number. Uses the Beckhoff library function MC_WriteParameter Returns TRUE when parameter is written. |
| m_PowerOff | Method |  | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Power off Axis.  Uses the Beckhoff library function MC_Power Returns TRUE if servo is disabled/not ready to move. |
| m_PowerOn | Method |  | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Power on Axis.  Uses the Beckhoff library function MC_Power Returns TRUE if servo is enabled/ready to move |
| m_ResetCalibration | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Reset the reference without performing any motion or changing the position. Uses the Beckhoff library function MC_Home Returns TRUE when calibration/reference is reset. |
| m_SetHomed | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Set the reference without performing any motion or changing position. Uses the Beckhoff library function MC_Home  Returns TRUE if reference is set. |
| m_SetPosition | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Set the actual Position with i_fPosition. Uses the Beckhoff library function MC_SetPosition Returns TRUE if actual position is set with i_fPosition |
| m_Stop | Method | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Stops an axis with a defined braking ramp and locks it against other motion commands. Uses the Beckhoff library function MC_Stop    Returns TRUE if axis has stopped. |
| m_UpdateAxisState | Method | TON | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Update the axis state. |
| m_WritePositionBias | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Write position bias.  Uses the Beckhoff library function MC_Home. Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.  Returns TRUE if servo is referenced AND ready to move. |
| m_setServoCommandError | Method |  | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Set servo command error |
| p_anActiveCamTables | Property | ARRAY [0..7] OF UINT | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | // Active cam tables |
| p_anActiveCamTables | Property | ARRAY [0..7] OF UINT | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | // Active cam tables |
| p_astCamtableState | Property | ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Couple state of each active cam table |
| p_astCamtableState | Property | ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Couple state of each active cam table |
| p_bAlwManualCtrl | Property | bool | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Allow Manual Control'  status |
| p_bStaAxisPowerOn | Property | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Get the status of the Axis. TRUE = enabled, FALSE = disabled. |
| p_bStaBrakeUnlocked | Property | BOOL | CM_ServoAX5000 | Get the status of the brake. TRUE = unlocked, FALSE = locked. |
| p_bStaEnable | Property | BOOL | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Enabled'  status |
| p_bStaHomed | Property | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| p_bStaInPos | Property | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Get the status of the position of the axis. TRUE = in position, FALSE = not in position. |
| p_bStaInPositionTolerance | Property | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Get the status of the position of the axis with tolerance. TRUE = in position, FALSE = not in position. |
| p_bStaInSynchronizedMotion | Property | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Get the status of servo is synchronised and moves synchronously |
| p_bStaReady | Property | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get status servo is ready to move |
| p_bStaReady | Property | BOOL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Get status servo is ready to move |
| [p_eAlarmState](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Property | E_Alarm_Severity | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Highest active alarm state |
| [p_eStaCoupleState](E_CM_Servo_CoupleState-%28DUT%29-GSBF_Common) | Property | E_CM_Servo_CoupleState | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Get couple state |
| p_fStaActAcc | Property | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get actual acceleration |
| p_fStaActPos | Property | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get actual position |
| p_fStaActSpeed | Property | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get actual velocity |
| p_fStaActTorque | Property | LREAL | CM_ServoAX5000 | Get fActualTorque |
| p_fStaModuloActPos | Property | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get actual position modulo |
| p_fStaModuloSetPos | Property | LREAL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Get the commanded position modulo |
| p_fStaPosDiff | Property | LREAL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Get actual lag distance |
| p_fStaReqPosition | Property | LREAL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Requested position at the start of a command |
| p_fStaSetAcc | Property | LREAL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Get commanded Acceleration |
| p_fStaSetJerk | Property | LREAL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Get commanded position |
| p_fStaSetPos | Property | LREAL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Get commanded position |
| p_fStaSetVelo | Property | LREAL | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Get the commanded speed |
| [p_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Property | ITF_AlarmCollector | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Status of the Alarm Collector |
| [p_itfAlarms](ITF_CM_ServoAX5000_Alarms-%28ITF%29-GSBF_Common) | Property | ITF_CM_ServoAX5000_Alarms | CM_ServoAX5000 | Gets the interface to the alarms |
| [p_itfConfig](ITF_CM_ServoAX5000_Config-%28ITF%29-GSBF_Common) | Property | ITF_CM_ServoAX5000_Config | CM_ServoAX5000 | Gets the interface to the configuration |
| [p_itfHardware](ITF_CM_ServoAX5000_Hardware-%28ITF%29-GSBF_Common) | Property | ITF_CM_ServoAX5000_Hardware | CM_ServoAX5000 | Gets the interface to the hardware |
| [p_itfStaReferenceSensor](ITF_DigitalInput-%28ITF%29-GSBF_Common) | Property | ITF_DigitalInput | CM_ServoAX5000 | Get the interface of the reference sensor. |
| [p_itfStatistics](ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common) | Property | ITF_CM_Base_Statistics | CM_ServoAX5000 | Gets the interface to the Statistics |
| p_nModuloSetTurns | Property | DINT | [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common) | Get commanded turns modulo |
| p_nStaDriveErrorCode | Property | UDINT | CM_ServoAX5000 | Get s_nDriveError |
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

- Extends: [CM_Servo_Base](CM_Servo_Base-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bExtReferenceSignal` | `BOOL` | External reference signal for custom reference methodes |



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfConfig` | [ITF_CM_ServoAX5000_Config](ITF_CM_ServoAX5000_Config-%28ITF%29-GSBF_Common) | Configuration struct as an interface |
| `s_fbConfig` | [FB_CM_ServoAX5000_Config](FB_CM_ServoAX5000_Config-%28POU%29-GSBF_Common) |  |
| `s_itfStatistics` | [ITF_CM_Base_Statistics](ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common) | Statistics |
| `s_fbStatistics` | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GSBF_Common) |  |
| `s_itfAlarms` | [ITF_CM_ServoAX5000_Alarms](ITF_CM_ServoAX5000_Alarms-%28ITF%29-GSBF_Common) |  |
| `s_fbAlarms` | [FB_CM_ServoAX5000_Alarms](FB_CM_ServoAX5000_Alarms-%28POU%29-GSBF_Common) |  |
| `s_fbHardware` | [FB_CM_ServoAX5000_Hardware](FB_CM_ServoAX5000_Hardware-%28POU%29-GSBF_Common) |  |
| `s_bForceLockBrake` | `BOOL` | Brake control |
| `s_bForceUnLockBrake` | `BOOL` |  |
| `s_bExecuteBrakeRelease` | `BOOL` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaBrakeUnlocked` | `BOOL` | CM_ServoAX5000 | Get the status of the brake. TRUE = unlocked, FALSE = locked. |
| `p_fStaActTorque` | `LREAL` | CM_ServoAX5000 | Get fActualTorque |
| `p_itfAlarms` | `ITF_CM_ServoAX5000_Alarms` | CM_ServoAX5000 | Gets the interface to the alarms |
| `p_itfConfig` | `ITF_CM_ServoAX5000_Config` | CM_ServoAX5000 | Gets the interface to the configuration |
| `p_itfHardware` | `ITF_CM_ServoAX5000_Hardware` | CM_ServoAX5000 | Gets the interface to the hardware |
| `p_itfStaReferenceSensor` | `ITF_DigitalInput` | CM_ServoAX5000 | Get the interface of the reference sensor. |
| `p_itfStatistics` | `ITF_CM_Base_Statistics` | CM_ServoAX5000 | Gets the interface to the Statistics |
| `p_nStaDriveErrorCode` | `UDINT` | CM_ServoAX5000 | Get s_nDriveError |
| `p_anActiveCamTables` | `ARRAY [0..7] OF UINT` | CM_Servo_Base | // Active cam tables |
| `p_astCamtableState` | `ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE` | CM_Servo_Base | Couple state of each active cam table |
| `p_bStaAxisPowerOn` | `BOOL` | CM_Servo_Base | Get the status of the Axis. TRUE = enabled, FALSE = disabled. |
| `p_bStaInPos` | `BOOL` | CM_Servo_Base | Get the status of the position of the axis. TRUE = in position, FALSE = not in position. |
| `p_bStaInPositionTolerance` | `BOOL` | CM_Servo_Base | Get the status of the position of the axis with tolerance. TRUE = in position, FALSE = not in position. |
| `p_bStaInSynchronizedMotion` | `BOOL` | CM_Servo_Base | Get the status of servo is synchronised and moves synchronously |
| `p_bStaReady` | `BOOL` | CM_Servo_Base | Get status servo is ready to move |
| `p_eStaCoupleState` | `E_CM_Servo_CoupleState` | CM_Servo_Base | Get couple state |
| `p_fStaModuloSetPos` | `LREAL` | CM_Servo_Base | Get the commanded position modulo |
| `p_fStaPosDiff` | `LREAL` | CM_Servo_Base | Get actual lag distance |
| `p_fStaReqPosition` | `LREAL` | CM_Servo_Base | Requested position at the start of a command |
| `p_fStaSetAcc` | `LREAL` | CM_Servo_Base | Get commanded Acceleration |
| `p_fStaSetJerk` | `LREAL` | CM_Servo_Base | Get commanded position |
| `p_fStaSetPos` | `LREAL` | CM_Servo_Base | Get commanded position |
| `p_fStaSetVelo` | `LREAL` | CM_Servo_Base | Get the commanded speed |
| `p_nModuloSetTurns` | `DINT` | CM_Servo_Base | Get commanded turns modulo |
| `p_anActiveCamTables` | `ARRAY [0..7] OF UINT` | CM_Encoder_Base | // Active cam tables |
| `p_astCamtableState` | `ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE` | CM_Encoder_Base | Couple state of each active cam table |
| `p_bStaHomed` | `BOOL` | CM_Encoder_Base | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| `p_bStaReady` | `BOOL` | CM_Encoder_Base | Get status servo is ready to move |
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
<summary><strong>m_BrakeLock</strong></summary>

Locks the brake of the servo.
</details>
<details>
<summary><strong>m_BrakeUnLock</strong></summary>

Unlocks the brake of the servo.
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
<summary><strong>m_Main</strong></summary>

Main method of the Control Module
</details>
<details>
<summary><strong>m_EmrStop <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Emergency Stop, stop the axis.
Uses the Beckhoff library function MC_Stop
Returns TRUE if axis is stopped.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_FastTask <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Call all the fast task function blocks inside this method.
Returns TRUE when METHOD is called
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_GearIn <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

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
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_GearInDyn <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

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
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_GearInDynGearRatio <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → LREAL</summary>

Set new gear ratio. 
Uses the Beckhoff library function MC_GearInDyn 
Returns TRUE if gear ratio was set successfully
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fGearRatio` | `LREAL` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
#### Returns
**LREAL**
</details>
<details>
<summary><strong>m_GearInMultiMaster <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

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
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_GearOut <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Deactivates a master-slave coupling. 
Uses the Beckhoff library function MC_GearOut 
Returns TRUE if axis was successfully uncoupled.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Halt <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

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
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Jog <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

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
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_MoveAbsolute <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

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
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_MoveRelative <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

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
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_MoveSuperImposed <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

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
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_MoveVelocity <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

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
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_PowerOff <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong></summary>

Power off Axis. 
Uses the Beckhoff library function MC_Power
Returns TRUE if servo is disabled/not ready to move.
</details>
<details>
<summary><strong>m_PowerOn <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong></summary>

Power on Axis. 
Uses the Beckhoff library function MC_Power
Returns TRUE if servo is enabled/ready to move
</details>
<details>
<summary><strong>m_Stop <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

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
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_UpdateAxisState <em>(inherited from <a href="CM_Servo_Base-%28POU%29-GSBF_Common">CM_Servo_Base</a>)</em></strong> → TON</summary>

Update the axis state.
#### Returns
**TON**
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
