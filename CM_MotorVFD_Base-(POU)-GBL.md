# CM_MotorVFD_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/CM_MotorVFD_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/CM_MotorVFD_Base.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_MotorVFD_Base {
        +m_Jog()
        +m_Main()
        +m_StartFwd()
        +m_StartRev()
        +m_Stop()
        +m_AddHmi(): BOOL
        +p_bStaMovingFwd
        +p_bStaMovingRev
        +p_bStaRunAtVelocity
    }

    class FB_CM_MotorDOL_Base {
    }

    CM_MotorVFD_Base --|> FB_CM_MotorDOL_Base : extends

    class ITF_CM_MotorVFD_Base {
        <<interface>>
    }

    CM_MotorVFD_Base ..|> ITF_CM_MotorVFD_Base : implements
```

## Relationships

### Inheritance/Extension

- Extends: `FB_CM_MotorDOL_Base`
### Interfaces/Implements

- Implements: `ITF_CM_MotorVFD_Base`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig_Base` |`ITF_CM_MotorVFD_Base_Config`| `s_fbConfig_Base` | Configuration struct as an interface |
| `s_fbConfig_Base` |`FB_CM_MotorVFD_Base_Config`| `` | Configuration struct as an interface |
| `s_bStaMovingFwd` |`BOOL`| `` | Status bit - Motor is running at wanted speed in forward direction |
| `s_bStaMovingRev` |`BOOL`| `` | Status bit - Motor is running at wanted speed in reverse direction |
| `s_bStaRunAtVelocity` |`BOOL`| `` | Status bit - Motor is running at wanted speed |
| `s_bStaStandstill` |`BOOL`| `` | Status bit - Speed is equal to zero |
| `s_bStaReversedDirection` |`BOOL`| `` | Status bit - Direction reversed |
| `s_fActSpeed` |`LREAL`| `` |  |
| `s_fActVelocity` |`LREAL`| `` |  |
| `s_bCmdQuickStop` |`BOOL`| `` | Command bit - Quick stop |
| `s_bCmdRun` |`BOOL`| `` | Command bit - Run |
| `s_bCmdJog` |`BOOL`| `` | Command bit - Jog |
| `s_bCmdReverseDirection` |`BOOL`| `` | Command bit - Invert direction |
| `s_fCmdSpeed` |`LREAL`| `` |  |
| `s_fCmdVelocity` |`LREAL`| `` |  |
| `s_itfStatistics_Base` |`ITF_CM_MotorVFD_Base_Statistics`| `s_fbStatistics_Base` | Statistics |
| `s_fbStatistics_Base` |`FB_CM_MotorVFD_Base_Statistics`| `` |  |
| `s_fbAlmReverseNotAllowed` |`FB_AlarmHandler`| `` | Warning |
| `s_fbAlmInvalidVelocity` |`FB_AlarmHandler`| `` | Warning |


## Methods

<details>
<summary><strong>_m_Alarms</strong></summary>

Monitor alarm conditions

</details>

<details>
<summary><strong>_m_Init</strong></summary>

Module initialization, set initial data.

</details>

<details>
<summary><strong>_m_InitInterfaces</strong> → BOOL;</summary>

Module initialization, set config interface.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfConfig` | `ITF_FB_Base_Config` | INPUT |  |
| `i_itfStatistics` | `ITF_FB_Base_Statistics` | INPUT |  |

#### Returns
**BOOL;**

</details>

<details>
<summary><strong>_m_States</strong></summary>

Set statusses of the control module.

</details>

<details>
<summary><strong>_m_Statistics</strong></summary>

Update statistical data.

</details>

<details>
<summary><strong>m_Jog</strong></summary>

Method to jog the motor, should be actively called to keep jogging.
Stops immediately when no longer called. 
Returns TRUE if motor is running at wanted speed AND in the wanted direction

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdFast` | `BOOL` | INPUT |  |
| `i_bCmdReverse` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

<details>
<summary><strong>m_StartFwd</strong></summary>

Method to move the motor. Call once to start, use m_Stop to stop.
Returns TRUE if motor is running at wanted speed AND in the wanted direction (Forward).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fCfgSpeed` | `LREAL` | INPUT |  |

</details>

<details>
<summary><strong>m_StartRev</strong></summary>

Method to, if allowed, reverse the motor. Call once to start, use m_Stop to stop.
Returns TRUE if motor is running AT wanted speed AND in the wanted direction (Reverse).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fCfgSpeed` | `LREAL` | INPUT |  |

</details>

<details>
<summary><strong>m_Stop</strong></summary>

Method to stop the motor, enables brake and returns true when velocity is zero.
Returns TRUE if motorspeed is equal to zero.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCfgQuickStop` | `BOOL` | INPUT |  |

</details>

## Properties

<details>
<summary><strong>p_bStaMovingFwd</strong></summary>

```st
PROPERTY p_bStaMovingFwd
```

</details>

<details>
<summary><strong>p_bStaMovingRev</strong></summary>

```st
PROPERTY p_bStaMovingRev
```

</details>

<details>
<summary><strong>p_bStaRunAtVelocity</strong></summary>

```st
PROPERTY p_bStaRunAtVelocity
```

</details>

<details>
<summary><strong>p_bStaStandstill</strong></summary>

```st
PROPERTY p_bStaStandstill
```

</details>

<details>
<summary><strong>p_fStaActSpeed</strong></summary>

```st
PROPERTY p_fStaActSpeed
```

</details>

