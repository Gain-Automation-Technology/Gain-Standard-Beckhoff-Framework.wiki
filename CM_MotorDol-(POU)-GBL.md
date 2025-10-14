# CM_MotorDol (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_MotorDol {
        +i_stConfig: ST_CM_MotorDol_Config
        +q_bStaReady: BOOL
        +q_bStaRunningFwd: BOOL
        +q_bStaRunningRev: BOOL
        +q_bStaStandstill: BOOL
        +m_Main()
        +m_StartFwd()
        +m_StartRev()
        +m_StatisticsReset()
        +m_Stop()
        +m_AddHmi(): BOOL
        +p_bStaEnable
        +p_bStaMovingFwd
        +p_bStaMovingRev
    }

    class FB_CM_Base {
    }

    CM_MotorDol --|> FB_CM_Base : extends

    class ITF_CM_MotorDol {
        <<interface>>
    }

    CM_MotorDol ..|> ITF_CM_MotorDol : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base](FB_CM_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_MotorDol`

## Related Components

This POU uses the following components:- `FB_AlarmHandler`- `FB_DigitalInput`- `FB_DigitalOutput`- `ST_CM_MotorDol_Config`- `ST_CM_MotorDol_Statistics`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` |[ST_CM_MotorDol_Config](ST_CM_MotorDol_Config-%28DUT%29-GBL)| `` | Reference to configuration of CM_MotorDol |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaReady` |`BOOL`| `` | Motor is ready to move |
| `q_bStaRunningFwd` |`BOOL`| `` | Motor is moving forward |
| `q_bStaRunningRev` |`BOOL`| `` | Motor is moving reverse |
| `q_bStaStandstill` |`BOOL`| `` | Motor is not moving |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_tonFbMotorTimeOutFeedback` |`TON`| `` | timers and timer values |
| `s_tonFbMotorReadyDelay` |`TON`| `` |  |
| `s_tofForwardBusy` |`TOF`| `` | delay before starting Reverse direction |
| `s_tofReverseBusy` |`TOF`| `` | delay before starting Forward direction |
| `s_tonStartDelayFwd` |`TON`| `` | delay before starting Fwd |
| `s_tonStartDelayRev` |`TON`| `` | delay before starting Rev |
| `s_tonOutputStartDelay` |`TON`| `` | delay on at output signal &#39;start&#39; |
| `s_fbAlmThermal` |`FB_AlarmHandler`| `` | The digital input Thermal Ok is inactive and the CM is enabled and the configuration bThermalContactAvailable is active. |
| `s_fbAlmFeedback` |`FB_AlarmHandler`| `` | The digital input Feedback Forward is not active in time while the motor is commanded to run in forward direction or the digital input Feedback Reverse is not active in time while the motor is commanded to run in reverse direction and the CM is enabled and the configuration bFeedbackContactAvailable is active. |
| `s_fbAlmEndSwitchFwd` |`FB_AlarmHandler`| `` | The digital input End Switch Forward is active while the motor is commanded to run in forward direction and the CM is enabled. |
| `s_fbAlmEndSwitchRev` |`FB_AlarmHandler`| `` | The digital input End Switch Reverse is active while the motor is commanded to run in reverse direction and the CM is enabled. |
| `s_bCmdFwd` |`BOOL`| `` | Commands |
| `s_bCmdRev` |`BOOL`| `` |  |
| `s_bStaReady` |`BOOL`| `` | Statusses |
| `s_bStaRunningFwd` |`BOOL`| `` |  |
| `s_bStaRunningRev` |`BOOL`| `` |  |
| `s_bStaStandstill` |`BOOL`| `` |  |
| `s_bAlwRunFwd` |`BOOL`| `` |  |
| `s_bAlwRunRev` |`BOOL`| `` |  |
| `s_stStatistics` |[ST_CM_MotorDol_Statistics](ST_CM_MotorDol_Statistics-%28DUT%29-GBL)| `` | Statistics |
| `s_fbThThermOk` |`FB_DigitalInput`| `` | Input feedback motor thermal ok |
| `s_fbFbForward` |`FB_DigitalInput`| `` | Input feedback direction motor forward |
| `s_fbFbReverse` |`FB_DigitalInput`| `` | Input feedback direction motor reverse |
| `s_fbEndSwitchFwd` |`FB_DigitalInput`| `` | Input end switch motor running forward |
| `s_fbEndSwitchRev` |`FB_DigitalInput`| `` | Input end switch motor running reverse |
| `s_fbStart` |`FB_DigitalOutput`| `` | Output control motor start |
| `s_fbForward` |`FB_DigitalOutput`| `` | Output control direction motor forward |
| `s_fbReverse` |`FB_DigitalOutput`| `` | Output control direction motor reverse |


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
<summary><strong>_m_Inputs</strong></summary>

Read hardware and module inputs. If applicable, apply filtering, scaling and/or conversion to local variables.

</details>

<details>
<summary><strong>_m_Logic</strong></summary>

Handle the internal logic of the control module.

</details>

<details>
<summary><strong>_m_Outputs</strong></summary>

Set hardware and module outputs.

</details>

<details>
<summary><strong>_m_Statistics</strong></summary>

Update statistical data.

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the Control Module

</details>

<details>
<summary><strong>m_StartFwd</strong></summary>

Start moving the motor forward.
Returns TRUE when motor is running forward

</details>

<details>
<summary><strong>m_StartRev</strong></summary>

Start moving the motor in reverse
Returns TRUE if motor is running in reverse

</details>

<details>
<summary><strong>m_StatisticsReset</strong></summary>

Reset all statistics.
Returns TRUE when reset is executed.

</details>

<details>
<summary><strong>m_Stop</strong></summary>

Stop the motor. 
Returns TRUE if motor has stopped.

</details>

## Properties

<details>
<summary><strong>p_bStaEnable</strong></summary>

```st
PROPERTY p_bStaEnable
```

</details>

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
<summary><strong>p_bStaReady</strong></summary>

```st
PROPERTY p_bStaReady
```

</details>

<details>
<summary><strong>p_bStaStandstill</strong></summary>

```st
PROPERTY p_bStaStandstill
```

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

```st
PROPERTY p_rstConfig
```

</details>

<details>
<summary><strong>p_rstStatistics</strong></summary>

```st
PROPERTY p_rstStatistics
```

</details>

