
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/CM_ServoEL72XX.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/CM_ServoEL72XX.TcPOU)


# CM_ServoEL72XX (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

CM_ServoAX5000 is used to control AX8000 series Servo Drives.
This control module extends the CM_Servo_Base and therefore inherits the properties and functionalities of CM_Servo_Base.

## Class Diagram
```mermaid
classDiagram
    class CM_ServoEL72XX {
        +i_bExtReferenceSignal : BOOL
        +i_bEmrStopOk : BOOL [CM_Servo_Base]
        +i_fOverride : LREAL [CM_Servo_Base]
        +i_bDisableForward : BOOL [CM_Servo_Base]
        +i_bDisableReverse : BOOL [CM_Servo_Base]
        +i_bDisableAxis : BOOL [CM_Servo_Base]
        +i_bReqEnable : BOOL [FB_CM_Base]
        +i_bReqReset : BOOL [FB_CM_Base]
        +i_bAlwManualCtrl : BOOL [FB_CM_Base]
        +i_bReqSimulation : BOOL [FB_CM_Base]
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_CM_Base]
        +p_bStaBrakeUnlocked : BOOL
        +p_fStaActTorque : LREAL
        +p_itfAlarms : ITF_CM_ServoEL72xx_Alarms
        +p_itfConfig : ITF_CM_ServoEL72XX_Config
        +p_itfHardware : ITF_CM_ServoEL72xx_Hardware
        +p_itfStaReferenceSensor : ITF_DigitalInput
        +p_itfStatistics : ITF_CM_Base_Statistics
        +p_nStaDriveErrorCode : UDINT
        +p_anActiveCamTables : ARRAY [0..7] OF UINT [CM_Servo_Base]
        +p_astCamtableState : ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE [CM_Servo_Base]
        +p_bStaAxisPowerOn : BOOL [CM_Servo_Base]
        +p_bStaInPos : BOOL [CM_Servo_Base]
        +p_bStaInPositionTolerance : BOOL [CM_Servo_Base]
        +p_bStaInSynchronizedMotion : BOOL [CM_Servo_Base]
        +p_bStaReady : BOOL [CM_Servo_Base]
        +p_eStaCoupleState : E_CM_Servo_CoupleState [CM_Servo_Base]
        +p_fStaModuloSetPos : LREAL [CM_Servo_Base]
        +p_fStaPosDiff : LREAL [CM_Servo_Base]
        +p_fStaReqPosition : LREAL [CM_Servo_Base]
        +p_fStaSetAcc : LREAL [CM_Servo_Base]
        +p_fStaSetJerk : LREAL [CM_Servo_Base]
        +p_fStaSetPos : LREAL [CM_Servo_Base]
        +p_fStaSetVelo : LREAL [CM_Servo_Base]
        +p_nModuloSetTurns : DINT [CM_Servo_Base]
        +p_bStaHomed : BOOL [CM_Encoder_Base]
        +p_fStaActAcc : LREAL [CM_Encoder_Base]
        +p_fStaActPos : LREAL [CM_Encoder_Base]
        +p_fStaActSpeed : LREAL [CM_Encoder_Base]
        +p_fStaModuloActPos : LREAL [CM_Encoder_Base]
        +p_nStaModuloActTurns : DINT [CM_Encoder_Base]
        +p_nStaNCErrorCode : UDINT [CM_Encoder_Base]
        +p_pIQAxis : POINTER TO AXIS_REF [CM_Encoder_Base]
        +p_rstAxisParameterSet : REFERENCE TO ST_AxisParameterSet [CM_Encoder_Base]
        +p_rstAxisRef : REFERENCE TO AXIS_REF [CM_Encoder_Base]
        +p_rstAxisStatus : REFERENCE TO ST_AxisStatus [CM_Encoder_Base]
        +p_stNcToPlc : NCTOPLC_AXIS_REF [CM_Encoder_Base]
        +p_bAlwManualCtrl : bool [FB_CM_Base]
        +p_bStaEnable : BOOL [FB_CM_Base]
        +p_eAlarmState : E_Alarm_Severity [FB_CM_Base]
        +p_itfAlarmCollector : ITF_AlarmCollector [FB_CM_Base]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_BrakeLock()
        +m_BrakeUnLock()
        +m_Home()
        +m_Main()
        +m_EmrStop() : BOOL [CM_Servo_Base]
        +m_FastTask() : BOOL [CM_Servo_Base]
        +m_GearIn() : BOOL [CM_Servo_Base]
        +m_GearInDyn() : BOOL [CM_Servo_Base]
        +m_GearInDynGearRatio() : LREAL [CM_Servo_Base]
        +m_GearInMultiMaster() : BOOL [CM_Servo_Base]
        +m_GearOut() : BOOL [CM_Servo_Base]
        +m_Halt() : BOOL [CM_Servo_Base]
        +m_Jog() : BOOL [CM_Servo_Base]
        +m_MoveAbsolute() : BOOL [CM_Servo_Base]
        +m_MoveRelative() : BOOL [CM_Servo_Base]
        +m_MoveSuperImposed() : BOOL [CM_Servo_Base]
        +m_MoveVelocity() : BOOL [CM_Servo_Base]
        +m_PowerOff() [CM_Servo_Base]
        +m_PowerOn() [CM_Servo_Base]
        +m_Stop() : BOOL [CM_Servo_Base]
        +m_UpdateAxisState() : TON [CM_Servo_Base]
        +m_AddAddOn() : ITF_CM_ServoAddOn [CM_Encoder_Base]
        +m_CalculateBiasOffset() : LREAL [CM_Encoder_Base]
        +m_NCReadParam() : BOOL [CM_Encoder_Base]
        +m_NCWriteBoolParam() : BOOL [CM_Encoder_Base]
        +m_NCWriteParam() : BOOL [CM_Encoder_Base]
        +m_ResetCalibration() : BOOL [CM_Encoder_Base]
        +m_SetHomed() : BOOL [CM_Encoder_Base]
        +m_SetPosition() : BOOL [CM_Encoder_Base]
        +m_setServoCommandError() [CM_Encoder_Base]
        +m_WritePositionBias() : BOOL [CM_Encoder_Base]
        +m_AddHmi() : ITF_Hmi_Base [FB_CM_Base]
    }

    class CM_Servo_Base {
    }

    CM_ServoEL72XX --|> CM_Servo_Base : extends

    class ITF_CM_ServoEL72XX {
        <<interface>>
    }

    CM_ServoEL72XX ..|> ITF_CM_ServoEL72XX : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bExtReferenceSignal` | `BOOL` |  | External reference signal for custom reference methodes |
| `i_bEmrStopOk` | `BOOL` | CM_Servo_Base | Emergency stop OK |
| `i_fOverride` | `LREAL` | CM_Servo_Base | Override % for movement |
| `i_bDisableForward` | `BOOL` | CM_Servo_Base | Forward disabled |
| `i_bDisableReverse` | `BOOL` | CM_Servo_Base | Reverse disabled |
| `i_bDisableAxis` | `BOOL` | CM_Servo_Base | Used for external disableling of axis |
| `i_bReqEnable` | `BOOL` | FB_CM_Base | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` | `BOOL` | FB_CM_Base | Request reset of all alarms. |
| `i_bAlwManualCtrl` | `BOOL` | FB_CM_Base | Allow manual control from HMI block |
| `i_bReqSimulation` | `BOOL` | FB_CM_Base | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | FB_CM_Base | Interface of the parent alarm collector |









## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaBrakeUnlocked` | `BOOL` |  | Get the status of the brake. TRUE = unlocked, FALSE = locked. |
| `p_fStaActTorque` | `LREAL` |  | Get fActualTorque |
| `p_itfAlarms` | `ITF_CM_ServoEL72xx_Alarms` |  | Gets the interface to the alarms |
| `p_itfConfig` | `ITF_CM_ServoEL72XX_Config` |  | Gets the interface to the configuration |
| `p_itfHardware` | `ITF_CM_ServoEL72xx_Hardware` |  | Gets the interface to the hardware |
| `p_itfStaReferenceSensor` | `ITF_DigitalInput` |  | Get the interface of the reference sensor. |
| `p_itfStatistics` | `ITF_CM_Base_Statistics` |  | Gets the interface to the Statistics |
| `p_nStaDriveErrorCode` | `UDINT` |  | Get s_nDriveError |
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
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_bForceReference` | `BOOL` | INPUT | Do allways a reference also when the axis is already referenced |
| `i_eHomingMode` | `MC_HomingMode` | INPUT | Determines how the calibration is performed. |
| `i_eBufferMode` | `MC_BufferMode` | INPUT | Buffer Mode, currently not implemented |
| `i_fPosition` | `LREAL` | INPUT | New position |
| `i_stOptions` | `ST_HomingOptions` | INPUT | Data structure containing additional, rarely used parameters. The input can normally remain open. |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the Control Module
</details>
<details>
<summary><strong>m_EmrStop <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Emergency Stop, stop the axis.
Uses the Beckhoff library function MC_Stop
Returns TRUE if axis is stopped.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_FastTask <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Call all the fast task function blocks inside this method.
Returns TRUE when METHOD is called
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_GearIn <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Activates a linear master-slave coupling (gear coupling). The gear ratio is fixed. 
Uses the Beckhoff library function MC_GearIn 
Returns TRUE if coupling was succesful
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fAcceleration` | `LREAL` | INPUT | New acceleration |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_fSlaveScale` | `LREAL` | INPUT | Scale slave axis |
| `i_fMasterScale` | `LREAL` | INPUT | Scale master axis |
| `i_itfMaster` | `ITF_CM_Encoder_Base` | INPUT | Interface ITF_CM_Encoder |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_GearInDyn <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Activates a linear master-slave coupling (gear coupling). The gear ratio can be adjusted dynamically.
Uses the Beckhoff library function MC_GearInDyn 
Returns TRUE if coupling was succesful
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fAcceleration` | `LREAL` | INPUT | New acceleration |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_fGearRatio` | `LREAL` | INPUT | Gear ratio action GearInDyn |
| `i_itfMaster` | `ITF_CM_Encoder_Base` | INPUT | Interface ITF_CM_Encoder |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_GearInDynGearRatio <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → LREAL</summary>

Set new gear ratio. 
Uses the Beckhoff library function MC_GearInDyn 
Returns TRUE if gear ratio was set successfully
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fGearRatio` | `LREAL` | INPUT | New gear ratio |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |
#### Returns
**LREAL**
</details>
<details>
<summary><strong>m_GearInMultiMaster <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Activates a linear master-slave coupling (gear coupling) for up to four different master axes. The gear ratio can be adjusted dynamically. 
Uses the Beckhoff library function MC_GearInMultiMaster 
Returns TRUE if coupling was succesful
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fAcceleration` | `LREAL` | INPUT | New acceleration |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_fGearRatio1` | `LREAL` | INPUT | Gearing ratio master 1 |
| `i_fGearRatio2` | `LREAL` | INPUT | Gearing ratio master 2 |
| `i_fGearRatio3` | `LREAL` | INPUT | Gearing ratio master 3 |
| `i_fGearRatio4` | `LREAL` | INPUT | Gearing ratio master 4 |
| `i_itfMaster1` | `ITF_CM_Encoder_Base` | INPUT | Interface ITF_CM_Encoder 1 |
| `i_itfMaster2` | `ITF_CM_Encoder_Base` | INPUT | Interface ITF_CM_Encoder 2 |
| `i_itfMaster3` | `ITF_CM_Encoder_Base` | INPUT | Interface ITF_CM_Encoder 3 |
| `i_itfMaster4` | `ITF_CM_Encoder_Base` | INPUT | Interface ITF_CM_Encoder 4 |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_GearOut <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Deactivates a master-slave coupling. 
Uses the Beckhoff library function MC_GearOut 
Returns TRUE if axis was successfully uncoupled.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Halt <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Stops an axis with a defined braking ramp. 
Uses the Beckhoff library function MC_Halt 
Returns TRUE if axis is stopped.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_eBufferMode` | `MC_BufferMode` | INPUT | Buffer Mode |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Jog <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

The command is executed with rising edge, and the axis is moved in positive direction of travel. 
Depending on the operation mode (see mode), the axis moves as long as the signal remains TRUE, 
or it stops automatically after a specified distance. During the motion no further signal edges are accepted 
(this includes the JogBackwards input). If signal edges occur simultaneously at the JogForward and JogBackwards inputs, 
JogForward has priority.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bJogForward` | `BOOL` | INPUT | Direction forward |
| `i_bJogBackwards` | `BOOL` | INPUT | Direction backwards |
| `i_fAcceleration` | `LREAL` | INPUT | New acceleration |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_fVelocity` | `LREAL` | INPUT | New velocity |
| `i_fPosition` | `LREAL` | INPUT | New end position |
| `i_eMode` | `E_JogMode` | INPUT | Jog mode |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_MoveAbsolute <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Start absolute movement. Give acceleration, deceleration, jerk, speed and position as input.
Uses the Beckhoff library function MC_MoveAbsolute  
Returns TRUE when movement is started
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fAcceleration` | `LREAL` | INPUT | New acceleration |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_fSpeed` | `LREAL` | INPUT | New Speed |
| `i_fPosition` | `LREAL` | INPUT | New end position |
| `i_eBufferMode` | `MC_BufferMode` | INPUT | Buffer Mode |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_MoveRelative <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Start relative movement. Give acceleration, deceleration, jerk, speed and position as input.
Uses the Beckhoff library function MC_MoveRelative   
Returns TRUE when movement is started
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fAcceleration` | `LREAL` | INPUT | New acceleration |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_fSpeed` | `LREAL` | INPUT | New Speed |
| `i_fPosition` | `LREAL` | INPUT | New end position |
| `i_eBufferMode` | `MC_BufferMode` | INPUT | Buffer Mode |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_MoveSuperImposed <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Starts a relative superimposed movement while the axis is already moving. 
Uses the Beckhoff library function MC_MoveSuperImposed 
Returns TRUE if superimposed movement was succesfully completed.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_eMode` | `E_SuperpositionMode` | INPUT | Super position mode |
| `i_fAcceleration` | `LREAL` | INPUT | Acceleration |
| `i_fDeceleration` | `LREAL` | INPUT | Deceleration |
| `i_fJerk` | `LREAL` | INPUT | Jerk |
| `i_fVelocityDiff` | `LREAL` | INPUT | Maximum velocity difference to the current velocity (basic velocity) of the axis (>0) |
| `i_fVelocityProcess` | `LREAL` | INPUT | Mean process speed in the axis (>0).If the basic velocity during superposition is constant, the set axis velocity can be specified |
| `i_fDistance` | `LREAL` | INPUT | Relative distance to catch up, may be positive and negative |
| `i_fLength` | `LREAL` | INPUT | Distance over which the superimposed movement is available. |
| `i_eAbortOption` | `E_SuperpositionAbortOption` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_MoveVelocity <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Start forwards movement. Give acceleration, deceleration, jerk, and speed as input.
Uses the Beckhoff library function MC_MoveVelocity  
Returns TRUE when the action is started.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fAcceleration` | `LREAL` | INPUT | New acceleration |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_fSpeed` | `LREAL` | INPUT | New Speed |
| `i_eDirection` | `MC_Direction` | INPUT | Direction |
| `i_eBufferMode` | `MC_BufferMode` | INPUT | Buffer Mode |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_PowerOff <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong></summary>

Power off Axis. 
Uses the Beckhoff library function MC_Power
Returns TRUE if servo is disabled/not ready to move.
</details>
<details>
<summary><strong>m_PowerOn <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong></summary>

Power on Axis. 
Uses the Beckhoff library function MC_Power
Returns TRUE if servo is enabled/ready to move
</details>
<details>
<summary><strong>m_Stop <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → BOOL</summary>

Stops an axis with a defined braking ramp and locks it against other motion commands.
Uses the Beckhoff library function MC_Stop   
Returns TRUE if axis has stopped.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_UpdateAxisState <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base">CM_Servo_Base</a>)</em></strong> → TON</summary>

Update the axis state.
#### Returns
**TON**
</details>
<details>
<summary><strong>m_AddAddOn <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_ServoAddOn">ITF_CM_ServoAddOn</a></summary>

Add AddOn (I_CM_ServoAddOn)
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | `ITF_CM_ServoAddOn` | INPUT | Interface I_CM_ServoAddOn |
#### Returns
**ITF_CM_ServoAddOn**
</details>
<details>
<summary><strong>m_CalculateBiasOffset <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → LREAL</summary>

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
<summary><strong>m_NCReadParam <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Reads the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_ReadParameter
Returns TRUE when parameter is read.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_nParameterNumber` | `INT` | INPUT | Parameter number to read |
| `q_fValue` | `LREAL` | OUTPUT | Readed parameter value |
| `q_bError` | `BOOL` | OUTPUT | Reading error |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_NCWriteBoolParam <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Writes the value given as input to the BOOL-parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteBoolParameter
Returns TRUE when BOOL parameter is written.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_nParameterNumber` | `INT` | INPUT | Parameter number to write |
| `i_bParaBoolValue` | `BOOL` | INPUT | Value to write |
| `q_bError` | `BOOL` | OUTPUT | Writing error |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_NCWriteParam <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Writes the value given as input to the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteParameter
Returns TRUE when parameter is written.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_nParameterNumber` | `INT` | INPUT | Parameter number to write |
| `i_nParaLRealValue` | `LREAL` | INPUT | Value to write |
| `q_bError` | `BOOL` | OUTPUT | Writing error |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ResetCalibration <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Reset the reference without performing any motion or changing the position.
Uses the Beckhoff library function MC_Home
Returns TRUE when calibration/reference is reset.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_SetHomed <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Set the reference without performing any motion or changing position.
Uses the Beckhoff library function MC_Home
 Returns TRUE if reference is set.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_SetPosition <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Set the actual Position with i_fPosition.
Uses the Beckhoff library function MC_SetPosition
Returns TRUE if actual position is set with i_fPosition
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fPosition` | `LREAL` | INPUT | New actual position |
| `i_bMode` | `BOOL` | INPUT | Relative =True, Absolute = False(Default) |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_setServoCommandError <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong></summary>

Auto-generated description for setServoCommandError.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sMessage` | `STRING` | INPUT | Error Value |
</details>
<details>
<summary><strong>m_WritePositionBias <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Write position bias. 
Uses the Beckhoff library function MC_Home.
Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.

Returns TRUE if servo is referenced AND ready to move.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_bForceReference` | `BOOL` | INPUT | Do allways a reference also when the axis is already referenced |
#### Returns
**BOOL**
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
