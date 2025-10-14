# ITF_CM_ServoBase (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_ServoBase.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_ServoBase.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ServoBase {
        <<interface>>
        +p_bStaAxisPowerOn : BOOL
        +p_bStaBrakeUnlocked : BOOL
        +p_bStaInPos : BOOL
        +p_bStaInPositionTolerance : BOOL
        +p_bStaInSynchronizedMotion : BOOL
        +p_bStaReady : BOOL
        +p_eStaCoupleState : E_CM_Servo_CoupleState
        +p_fStaModuloSetPos : LREAL
        +p_fStaPosDiff : LREAL
        +p_fStaReqPosition : LREAL
        +m_BrakeLock()
        +m_BrakeUnLock()
        +m_EmrStop() BOOL
        +m_GearIn() BOOL
        +m_GearInDyn() BOOL
        +m_GearInDynGearRatio() BOOL
        +m_GearInMultiMaster() BOOL
        +m_GearOut() BOOL
        +m_Halt() BOOL
        +m_Home() BOOL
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
    class ITF_CM_ServoBase interfaceClass
```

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
<summary><strong>m_EmrStop</strong> → BOOL</summary>

Emr stop

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_GearIn</strong> → BOOL</summary>

Gear in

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

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_GearInDyn</strong> → BOOL</summary>

Gear in dyn

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fGearRatio` | `LREAL` | INPUT |  |
| `i_itfMaster` | `ITF_CM_Encoder` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_GearInDynGearRatio</strong> → BOOL</summary>

Gear in dyn gear ratio

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fGearRatio` | `LREAL` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_GearInMultiMaster</strong> → BOOL</summary>

Gear in multi master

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

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_GearOut</strong> → BOOL</summary>

Gear out

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_Halt</strong> → BOOL</summary>

Halt

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_eBufferMode` | `MC_BufferMode` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_Home</strong> → BOOL</summary>

Home

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_bForceReference` | `BOOL` | INPUT |  |
| `i_eHomingMode` | `MC_HomingMOde` | INPUT |  |
| `i_eBufferMode` | `MC_BufferMode` | INPUT |  |
| `i_fPosition` | `LREAL` | INPUT |  |
| `i_stOptions` | `ST_HomingOptions` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_MoveAbsolute</strong> → BOOL</summary>

Move absolute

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
<summary><strong>m_MoveRelative</strong> → BOOL</summary>

Move relative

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
<summary><strong>m_MoveSuperImposed</strong> → BOOL</summary>

Move super imposed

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
<summary><strong>m_MoveVelocity</strong> → BOOL</summary>

Move velocity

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
<summary><strong>m_PowerOff</strong> → BOOL</summary>

Power off

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_PowerOn</strong> → BOOL</summary>

Power on

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_Stop</strong> → BOOL</summary>

Disable functionality

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |

#### Returns
**BOOL**
</details>

## Properties

<details>
<summary><strong>p_bStaAxisPowerOn</strong></summary>

Get the status of the Axis. TRUE = enabled, FALSE = disabled.

```st
PROPERTY p_bStaAxisPowerOn : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaBrakeUnlocked</strong></summary>

Get the status of the brake. TRUE = unlocked, FALSE = locked.

```st
PROPERTY p_bStaBrakeUnlocked : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaInPos</strong></summary>

Get the status of the position of the axis. TRUE = in position, FALSE = not in position.

```st
PROPERTY p_bStaInPos : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaInPositionTolerance</strong></summary>

Get the status of the position of the axis with tolerance. TRUE = in position, FALSE = not in position.

```st
PROPERTY p_bStaInPositionTolerance : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaInSynchronizedMotion</strong></summary>

Get the status of servo is synchronised and moves synchronously

```st
PROPERTY p_bStaInSynchronizedMotion : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaReady</strong></summary>

Get status servo is ready to move

```st
PROPERTY p_bStaReady : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_eStaCoupleState</strong></summary>

Get couple state

```st
PROPERTY p_eStaCoupleState : E_CM_Servo_CoupleState
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaModuloSetPos</strong></summary>

Get the commanded position modulo

```st
PROPERTY p_fStaModuloSetPos : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaPosDiff</strong></summary>

Get actual lag distance

```st
PROPERTY p_fStaPosDiff : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaReqPosition</strong></summary>

Requested position at the start of a command

```st
PROPERTY p_fStaReqPosition : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fStaSetAcc</strong></summary>

Get commanded Acceleration

```st
PROPERTY p_fStaSetAcc : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaSetJerk</strong></summary>

Get commanded position

```st
PROPERTY p_fStaSetJerk : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaSetPos</strong></summary>

Get commanded position

```st
PROPERTY p_fStaSetPos : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaSetVelo</strong></summary>

Get the commanded speed

```st
PROPERTY p_fStaSetVelo : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfStaReferenceSensor</strong></summary>

Get the interface of the reference sensor.

```st
PROPERTY p_itfStaReferenceSensor : ITF_IO_DigitalInput
```

**Access:** Read

</details>

<details>
<summary><strong>p_nModuloSetTurns</strong></summary>

Get commanded turns modulo

```st
PROPERTY p_nModuloSetTurns : DINT
```

**Access:** Read

</details>

