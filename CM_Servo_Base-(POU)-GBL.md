# CM_Servo_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_Servo_Base {
        +i_bEmrStopOk: BOOL
        +i_fOverride: LREAL
        +i_bDisableForward: BOOL = FALSE
        +i_bDisableReverse: BOOL = FALSE
        +i_bDisableAxis: BOOL
        +i_bExtReferenceSignal: BOOL
        +m_BrakeLock()
        +m_BrakeUnLock()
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
        +m_AddHmi(): BOOL
        +p_anActiveCamTables
        +p_astCamtableState
        +p_bStaAxisPowerOn
    }

    class CM_Encoder {
    }

    CM_Servo_Base --|> CM_Encoder : extends

    class ITF_CM_ServoBase {
        <<interface>>
    }

    CM_Servo_Base ..|> ITF_CM_ServoBase : implements
```

## Relationships

### Inheritance/Extension

- Extends: [CM_Encoder](CM_Encoder-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_ServoBase`

## 🔗 Related Components

This component uses the following components:

- `FB_AlarmHandler`
- `FB_DigitalInput`
- `FB_SoEReset`
- `ITF_CM_Encoder`
- `MC_GearIn`
- `MC_GearInDyn`
- `MC_GearInMultiMaster`
- `MC_GearOut`
- `MC_Halt`
- `MC_Jog`
- `MC_MoveAbsolute`
- `MC_MoveRelative`
- `MC_MoveSuperImposed`
- `MC_MoveVelocity`
- `MC_Power`
- `MC_Stop`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bEmrStopOk` |`BOOL`| `` | Emergency stop OK |
| `i_fOverride` |`LREAL`| `` | Override % for movement |
| `i_bDisableForward` |`BOOL`| `FALSE` | Forward disabled |
| `i_bDisableReverse` |`BOOL`| `FALSE` | Reverse disabled |
| `i_bDisableAxis` |`BOOL`| `` | Used for external disableling of axis |
| `i_bExtReferenceSignal` |`BOOL`| `` | External reference signal for custom reference methodes |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_iMaster1` |`ITF_CM_Encoder`| `` | Interfaces to master axis |
| `s_iMaster2` |`ITF_CM_Encoder`| `` |  |
| `s_iMaster3` |`ITF_CM_Encoder`| `` |  |
| `s_iMaster4` |`ITF_CM_Encoder`| `` |  |
| `s_DtReference` |`FB_DigitalInput`| `` | Reference switch |
| `s_bForceLockBrake` |`BOOL`| `` | Brake control |
| `s_bForceUnLockBrake` |`BOOL`| `` |  |
| `s_bExecuteBrakeRelease` |`BOOL`| `` |  |
| `s_bPowerAxisEnable` |`BOOL`| `` | Input bit |
| `s_bAxisPowerOn` |`BOOL`| `` | auxiliary bit: Axis enable cmd |
| `s_fReqPosition` |`LREAL`| `` | Requested position at the start of a command |
| `s_fbPowerAxis` |`MC_Power`| `` |  |
| `s_fbMoveAbs1` |`MC_MoveAbsolute`| `` |  |
| `s_fbMoveAbs2` |`MC_MoveAbsolute`| `` |  |
| `s_fbMoveRelative1` |`MC_MoveRelative`| `` |  |
| `s_fbMoveRelative2` |`MC_MoveRelative`| `` |  |
| `s_fbMoveVelocity1` |`MC_MoveVelocity`| `` |  |
| `s_fbMoveVelocity2` |`MC_MoveVelocity`| `` |  |
| `s_fbMoveSuperImposed` |`MC_MoveSuperImposed`| `` |  |
| `s_fbJog` |`MC_Jog`| `` |  |
| `s_fbHaltAxis` |`MC_Halt`| `` |  |
| `s_fbStopAxis` |`MC_Stop`| `` |  |
| `s_fbGearIn` |`MC_GearIn`| `` |  |
| `s_fbGearInDyn` |`MC_GearInDyn`| `` |  |
| `s_fbGearInMultiMaster` |`MC_GearInMultiMaster`| `` |  |
| `s_fbGearOut` |`MC_GearOut`| `` |  |
| `s_fbSoEResetDrive` |`FB_SoEReset`| `` |  |
| `s_fbAlmServoDrive` |`FB_AlarmHandler`| `` | Error message from servo drive. Errorcode in s_stHmi. nErrorCode |
| `s_fbAlmRefToLong` |`FB_AlarmHandler`| `` | The traveling distance is too long at a reference run |
| `s_fbAlmPower` |`FB_AlarmHandler`| `` | The drive has no power |
| `s_fbAlmRefRunning` |`FB_AlarmHandler`| `` | Reference run is active |
| `s_fbAlmNotRef` |`FB_AlarmHandler`| `` | The drive must be referenced |
| `s_bIgnoreAtPos` |`BOOL`| `` |  |


## Methods

<details>
<summary><strong>_m_Alarms</strong></summary>

Monitor alarm conditions.

</details>

<details>
<summary><strong>_m_BrakeControl</strong></summary>

Control of the brake, request to lock or unlock.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bExecute` | `BOOL` | INPUT |  |
| `i_bReqLock` | `BOOL` | INPUT |  |
| `i_bReqUnlock` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>_m_CallMCFunctions</strong></summary>

Call MC Functions like MC_Home, MC_Reset, MC_Read/WriteParameter

</details>

<details>
<summary><strong>_m_CallMCPower</strong></summary>

Power on the axis.
Returns TRUE when enable command is executed.

</details>

<details>
<summary><strong>_m_Init</strong></summary>

Module initialization, set initial data.

</details>

<details>
<summary><strong>_m_Inputs</strong></summary>

Read hardware and module inputs. If applicable, apply filtering, scaling and/or conversion to local variables.

</details>

<details>
<summary><strong>_m_Reset</strong></summary>

Reset possible alarms and restart sequencer. 
Returns current step of reset sequencer

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdReset` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_BrakeLock</strong></summary>

Locks the brake of the servo.

</details>

<details>
<summary><strong>m_BrakeUnLock</strong></summary>

Unlocks the brake of the servo.

</details>

<details>
<summary><strong>m_EmrStop</strong></summary>

Emergency Stop, stop the axis.
Uses the Beckhoff library function MC_Stop
Returns TRUE if axis is stopped.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |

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
| `i_itfMaster` | `ITF_CM_Encoder` | INPUT |  |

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
| `i_itfMaster` | `ITF_CM_Encoder` | INPUT |  |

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
| `i_itfMaster1` | `ITF_CM_Encoder` | INPUT |  |
| `i_itfMaster2` | `ITF_CM_Encoder` | INPUT |  |
| `i_itfMaster3` | `ITF_CM_Encoder` | INPUT |  |
| `i_itfMaster4` | `ITF_CM_Encoder` | INPUT |  |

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

</details>

<details>
<summary><strong>m_UpdateAxisState</strong></summary>

Update the axis state.

</details>

## Properties

<details>
<summary><strong>p_anActiveCamTables</strong></summary>

```st
PROPERTY p_anActiveCamTables
```

</details>

<details>
<summary><strong>p_astCamtableState</strong></summary>

```st
PROPERTY p_astCamtableState
```

</details>

<details>
<summary><strong>p_bStaAxisPowerOn</strong></summary>

```st
PROPERTY p_bStaAxisPowerOn
```

</details>

<details>
<summary><strong>p_bStaBrakeUnlocked</strong></summary>

```st
PROPERTY p_bStaBrakeUnlocked
```

</details>

<details>
<summary><strong>p_bStaInPos</strong></summary>

```st
PROPERTY p_bStaInPos
```

</details>

<details>
<summary><strong>p_bStaInPositionTolerance</strong></summary>

```st
PROPERTY p_bStaInPositionTolerance
```

</details>

<details>
<summary><strong>p_bStaInSynchronizedMotion</strong></summary>

```st
PROPERTY p_bStaInSynchronizedMotion
```

</details>

<details>
<summary><strong>p_bStaReady</strong></summary>

```st
PROPERTY p_bStaReady
```

</details>

<details>
<summary><strong>p_eStaCoupleState</strong></summary>

```st
PROPERTY p_eStaCoupleState
```

</details>

<details>
<summary><strong>p_fStaActTorque</strong></summary>

```st
PROPERTY p_fStaActTorque
```

</details>

<details>
<summary><strong>p_fStaModuloSetPos</strong></summary>

```st
PROPERTY p_fStaModuloSetPos
```

</details>

<details>
<summary><strong>p_fStaPosDiff</strong></summary>

```st
PROPERTY p_fStaPosDiff
```

</details>

<details>
<summary><strong>p_fStaReqPosition</strong></summary>

```st
PROPERTY p_fStaReqPosition
```

</details>

<details>
<summary><strong>p_fStaSetAcc</strong></summary>

```st
PROPERTY p_fStaSetAcc
```

</details>

<details>
<summary><strong>p_fStaSetJerk</strong></summary>

```st
PROPERTY p_fStaSetJerk
```

</details>

<details>
<summary><strong>p_fStaSetPos</strong></summary>

```st
PROPERTY p_fStaSetPos
```

</details>

<details>
<summary><strong>p_fStaSetVelo</strong></summary>

```st
PROPERTY p_fStaSetVelo
```

</details>

<details>
<summary><strong>p_itfStaReferenceSensor</strong></summary>

```st
PROPERTY p_itfStaReferenceSensor
```

</details>

<details>
<summary><strong>p_nModuloSetTurns</strong></summary>

```st
PROPERTY p_nModuloSetTurns
```

</details>

