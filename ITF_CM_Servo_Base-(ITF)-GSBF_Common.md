[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_Servo_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_Servo_Base.TcIO)


# ITF_CM_Servo_Base (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Servo_Base {
        <<interface>>
        +p_bStaAxisPowerOn : BOOL
        +p_bStaDirectionForwardEnabled : BOOL
        +p_bStaDirectionReverseEnabled : BOOL
        +p_bStaInPos : BOOL
        +p_bStaInPositionTolerance : BOOL
        +p_bStaInSynchronizedMotion : BOOL
        +p_eStaCoupleState : E_CM_Servo_CoupleState
        +p_fStaModuloSetPos : LREAL
        +p_fStaPosDiff : LREAL
        +p_fStaReqPosition : LREAL
        +p_fStaSetAcc : LREAL
        +p_fStaSetJerk : LREAL
        +p_fStaSetPos : LREAL
        +p_fStaSetVelo : LREAL
        +p_nModuloSetTurns : DINT
        +m_EmrStop() BOOL
        +m_GearIn() BOOL
        +m_GearInDyn() BOOL
        +m_GearInDynGearRatio() BOOL
        +m_GearInMultiMaster() BOOL
        +m_GearOut() BOOL
        +m_Halt() BOOL
        +m_Home() BOOL
        +m_Jog() BOOL
        +m_MoveAbsolute() BOOL
        +m_MoveRelative() BOOL
        +m_MoveSuperImposed() BOOL
        +m_MoveVelocity() BOOL
        +m_PowerOff() BOOL
        +m_PowerOn() BOOL
        +m_Stop() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Servo_Base:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bStaAxisPowerOn` | `BOOL` | Get the status of the Axis. TRUE = enabled, FALSE = disabled. |
| `p_bStaDirectionForwardEnabled` | `BOOL` |  |
| `p_bStaDirectionReverseEnabled` | `BOOL` |  |
| `p_bStaInPos` | `BOOL` | Get the status of the position of the axis. TRUE = in position, FALSE = not in position. |
| `p_bStaInPositionTolerance` | `BOOL` | Get the status of the position of the axis with tolerance. TRUE = in position, FALSE = not in position. |
| `p_bStaInSynchronizedMotion` | `BOOL` | Get the status of servo is synchronised and moves synchronously |
| `p_eStaCoupleState` | [E_CM_Servo_CoupleState](E_CM_Servo_CoupleState-%28DUT%29-GSBF_Common) | Get couple state |
| `p_fStaModuloSetPos` | `LREAL` | Get the commanded position modulo |
| `p_fStaPosDiff` | `LREAL` | Get actual lag distance |
| `p_fStaReqPosition` | `LREAL` | Requested position at the start of a command |
| `p_fStaSetAcc` | `LREAL` | Get commanded Acceleration |
| `p_fStaSetJerk` | `LREAL` | Get commanded position |
| `p_fStaSetPos` | `LREAL` | Get commanded position |
| `p_fStaSetVelo` | `LREAL` | Get the commanded speed |
| `p_nModuloSetTurns` | `DINT` | Get commanded turns modulo |
## Methods

<details>
<summary><strong>m_EmrStop</strong> → BOOL</summary>

Emergency Stop, stop the axis.
Uses the Beckhoff library function MC_Stop
Returns TRUE if axis is stopped.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - Emergency Stop, stop the axis.
Uses the Beckhoff library function MC_Stop
Returns TRUE if axis is stopped.
</details>

<details>
<summary><strong>m_GearIn</strong> → BOOL</summary>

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
| `i_itfMaster` | [ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-%28ITF%29-GSBF_Common) | INPUT | Interface ITF_CM_Encoder |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - Activates a linear master-slave coupling (gear coupling). The gear ratio is fixed. 
Uses the Beckhoff library function MC_GearIn 
Returns TRUE if coupling was succesful
</details>

<details>
<summary><strong>m_GearInDyn</strong> → BOOL</summary>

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
| `i_itfMaster` | [ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-%28ITF%29-GSBF_Common) | INPUT | Interface ITF_CM_Encoder |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - Activates a linear master-slave coupling (gear coupling). The gear ratio can be adjusted dynamically.
Uses the Beckhoff library function MC_GearInDyn 
Returns TRUE if coupling was succesful
</details>

<details>
<summary><strong>m_GearInDynGearRatio</strong> → BOOL</summary>

Set new gear ratio. 
Uses the Beckhoff library function MC_GearInDyn 
Returns TRUE if gear ratio was set successfully

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fGearRatio` | `LREAL` | INPUT | New gear ratio |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - Set new gear ratio. 
Uses the Beckhoff library function MC_GearInDyn 
Returns TRUE if gear ratio was set successfully
</details>

<details>
<summary><strong>m_GearInMultiMaster</strong> → BOOL</summary>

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
| `i_itfMaster1` | [ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-%28ITF%29-GSBF_Common) | INPUT | Interface ITF_CM_Encoder 1 |
| `i_itfMaster2` | [ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-%28ITF%29-GSBF_Common) | INPUT | Interface ITF_CM_Encoder 2 |
| `i_itfMaster3` | [ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-%28ITF%29-GSBF_Common) | INPUT | Interface ITF_CM_Encoder 3 |
| `i_itfMaster4` | [ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-%28ITF%29-GSBF_Common) | INPUT | Interface ITF_CM_Encoder 4 |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - Activates a linear master-slave coupling (gear coupling) for up to four different master axes. The gear ratio can be adjusted dynamically. 
Uses the Beckhoff library function MC_GearInMultiMaster 
Returns TRUE if coupling was succesful
</details>

<details>
<summary><strong>m_GearOut</strong> → BOOL</summary>

Deactivates a master-slave coupling. 
Uses the Beckhoff library function MC_GearOut 
Returns TRUE if axis was successfully uncoupled.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - Deactivates a master-slave coupling. 
Uses the Beckhoff library function MC_GearOut 
Returns TRUE if axis was successfully uncoupled.
</details>

<details>
<summary><strong>m_Halt</strong> → BOOL</summary>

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
**BOOL** - Stops an axis with a defined braking ramp. 
Uses the Beckhoff library function MC_Halt 
Returns TRUE if axis is stopped.
</details>

<details>
<summary><strong>m_Home</strong> → BOOL</summary>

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

#### Returns
**BOOL** - Move/Home to the reference position. 
Uses the Beckhoff library function MC_Home.
Do a reference run by using the Beckhoff library function MC_Home.

Returns TRUE if servo is referenced AND ready to move.
</details>

<details>
<summary><strong>m_Jog</strong> → BOOL</summary>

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
<summary><strong>m_MoveAbsolute</strong> → BOOL</summary>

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
**BOOL** - Start absolute movement. Give acceleration, deceleration, jerk, speed and position as input.
Uses the Beckhoff library function MC_MoveAbsolute  
Returns TRUE when movement is started
</details>

<details>
<summary><strong>m_MoveRelative</strong> → BOOL</summary>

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
**BOOL** - Start relative movement. Give acceleration, deceleration, jerk, speed and position as input.
Uses the Beckhoff library function MC_MoveRelative   
Returns TRUE when movement is started
</details>

<details>
<summary><strong>m_MoveSuperImposed</strong> → BOOL</summary>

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
| `i_eAbortOption` | `E_SuperpositionAbortOption` | INPUT | Abort option |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - Starts a relative superimposed movement while the axis is already moving. 
Uses the Beckhoff library function MC_MoveSuperImposed 
Returns TRUE if superimposed movement was succesfully completed.
</details>

<details>
<summary><strong>m_MoveVelocity</strong> → BOOL</summary>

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
**BOOL** - Start forwards movement. Give acceleration, deceleration, jerk, and speed as input.
Uses the Beckhoff library function MC_MoveVelocity  
Returns TRUE when the action is started.
</details>

<details>
<summary><strong>m_PowerOff</strong> → BOOL</summary>

Power off Axis. 
Uses the Beckhoff library function MC_Power
Returns TRUE if servo is disabled/not ready to move.

#### Returns
**BOOL** - Power off Axis. 
Uses the Beckhoff library function MC_Power
Returns TRUE if servo is disabled/not ready to move.
</details>

<details>
<summary><strong>m_PowerOn</strong> → BOOL</summary>

Power on Axis. 
Uses the Beckhoff library function MC_Power
Returns TRUE if servo is enabled/ready to move

#### Returns
**BOOL** - Power on Axis. 
Uses the Beckhoff library function MC_Power
Returns TRUE if servo is enabled/ready to move
</details>

<details>
<summary><strong>m_Stop</strong> → BOOL</summary>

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
**BOOL** - Stops an axis with a defined braking ramp and locks it against other motion commands.
Uses the Beckhoff library function MC_Stop   
Returns TRUE if axis has stopped.
</details>

