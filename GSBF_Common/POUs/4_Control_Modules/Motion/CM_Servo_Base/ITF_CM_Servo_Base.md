
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Servo_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_Servo_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_Servo_Base.TcIO)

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
| `p_bStaInPos` | `BOOL` | Get the status of the position of the axis. TRUE = in position, FALSE = not in position. |
| `p_bStaInPositionTolerance` | `BOOL` | Get the status of the position of the axis with tolerance. TRUE = in position, FALSE = not in position. |
| `p_bStaInSynchronizedMotion` | `BOOL` | Get the status of servo is synchronised and moves synchronously |
| `p_eStaCoupleState` | [E_CM_Servo_CoupleState](GSBF_Common/DUTs/E_CM_Servo_CoupleState) | Get couple state |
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

Auto-generated description for EmrStop (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_GearIn</strong> → BOOL</summary>

Auto-generated description for GearIn (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fAcceleration` | `LREAL` | INPUT | New acceleration |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_fSlaveScale` | `LREAL` | INPUT | Scale slave axis |
| `i_fMasterScale` | `LREAL` | INPUT | Scale master axis |
| `i_itfMaster` | [ITF_CM_Encoder_Base](GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/ITF_CM_Encoder_Base) | INPUT | Interface ITF_CM_Encoder |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_GearInDyn</strong> → BOOL</summary>

Auto-generated description for GearInDyn (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fAcceleration` | `LREAL` | INPUT | New acceleration |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_fGearRatio` | `LREAL` | INPUT | Gear ratio action GearInDyn |
| `i_itfMaster` | [ITF_CM_Encoder_Base](GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/ITF_CM_Encoder_Base) | INPUT | Interface ITF_CM_Encoder |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_GearInDynGearRatio</strong> → BOOL</summary>

Auto-generated description for GearInDynGearRatio (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fGearRatio` | `LREAL` | INPUT | New gear ratio |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_GearInMultiMaster</strong> → BOOL</summary>

Auto-generated description for GearInMultiMaster (returns BOOL).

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
| `i_itfMaster1` | [ITF_CM_Encoder_Base](GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/ITF_CM_Encoder_Base) | INPUT | Interface ITF_CM_Encoder 1 |
| `i_itfMaster2` | [ITF_CM_Encoder_Base](GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/ITF_CM_Encoder_Base) | INPUT | Interface ITF_CM_Encoder 2 |
| `i_itfMaster3` | [ITF_CM_Encoder_Base](GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/ITF_CM_Encoder_Base) | INPUT | Interface ITF_CM_Encoder 3 |
| `i_itfMaster4` | [ITF_CM_Encoder_Base](GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/ITF_CM_Encoder_Base) | INPUT | Interface ITF_CM_Encoder 4 |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_GearOut</strong> → BOOL</summary>

Auto-generated description for GearOut (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_Halt</strong> → BOOL</summary>

Auto-generated description for Halt (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_eBufferMode` | `MC_BufferMode` | INPUT | Buffer Mode |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_Home</strong> → BOOL</summary>

Auto-generated description for Home (returns BOOL).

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
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_Jog</strong> → BOOL</summary>

Auto-generated description for Jog (returns BOOL).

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
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_MoveAbsolute</strong> → BOOL</summary>

Auto-generated description for MoveAbsolute (returns BOOL).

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
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_MoveRelative</strong> → BOOL</summary>

Auto-generated description for MoveRelative (returns BOOL).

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
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_MoveSuperImposed</strong> → BOOL</summary>

Auto-generated description for MoveSuperImposed (returns BOOL).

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
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_MoveVelocity</strong> → BOOL</summary>

Auto-generated description for MoveVelocity (returns BOOL).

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
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_PowerOff</strong> → BOOL</summary>

Auto-generated description for PowerOff (returns BOOL).

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_PowerOn</strong> → BOOL</summary>

Auto-generated description for PowerOn (returns BOOL).

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_Stop</strong> → BOOL</summary>

Auto-generated description for Stop (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_sLogHint` | `STRING` | INPUT | Extra hint to write to log file |

#### Returns
**BOOL** - s BOOL).
</details>

