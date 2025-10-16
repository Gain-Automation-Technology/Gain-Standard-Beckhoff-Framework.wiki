# CM_MotorDol_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/CM_MotorDol_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/CM_MotorDol_Base.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_MotorDol_Base {
        +m_StartFwd()
        +m_StartRev()
        +m_Stop()
        +m_AddHmi(): BOOL
        +p_bStaReady
        +p_bStaRunningFwd
        +p_bStaRunningRev
    }

    class FB_CM_Base {
    }

    CM_MotorDol_Base --|> FB_CM_Base : extends

    class ITF_CM_MotorDol_Base {
        <<interface>>
    }

    CM_MotorDol_Base ..|> ITF_CM_MotorDol_Base : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base](FB_CM_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_MotorDol_Base`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig_Base` |`ITF_CM_MotorDol_Base_Config`| `` | Configuration struct as an interface |
| `s_fbConfig_Base` |`FB_CM_MotorDol_Base_Config`| `` |  |
| `s_itfStatistics_Base` |`ITF_CM_MotorDol_Base_Statistics`| `` | Statistics |
| `s_fbStatistics_Base` |`FB_CM_MotorDol_Base_Statistics`| `` |  |
| `s_tofForwardBusy` |`TOF`| `` | Delay before starting Reverse direction |
| `s_tofReverseBusy` |`TOF`| `` | Delay before starting Forward direction |
| `s_tonStartDelayFwd` |`TON`| `` | Delay before starting Fwd |
| `s_tonStartDelayRev` |`TON`| `` | Delay before starting Rev |
| `s_tonOutputStartDelay` |`TON`| `` | Delay on at output signal &#39;start&#39; |
| `s_bCmdFwd` |`BOOL`| `` | Commands |
| `s_bCmdRev` |`BOOL`| `` |  |
| `s_bCmdOutput_Start` |`BOOL`| `` | Command to set the output &#39;Start&#39; to true |
| `s_bCmdOutput_Fwd` |`BOOL`| `` | Command to set the output &#39;Forward&#39; to true |
| `s_bCmdOutput_Rev` |`BOOL`| `` | Command to set the output &#39;Reverse&#39; to true |
| `s_bStaReady` |`BOOL`| `` | Statusses |
| `s_bStaRunningFwd` |`BOOL`| `` |  |
| `s_bStaRunningRev` |`BOOL`| `` |  |
| `s_bStaStandstill` |`BOOL`| `` |  |


## Methods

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
| `i_itfConfig` | `ITF_BaseExt_Config` | INPUT |  |
| `i_itfStatistics` | `ITF_BaseExt_Statistics` | INPUT |  |

#### Returns
**BOOL;**

</details>

<details>
<summary><strong>_m_Logic</strong></summary>

Handle the internal logic of the control module.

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
<summary><strong>m_Stop</strong></summary>

Stop the motor. 
Returns TRUE if motor has stopped.

</details>

## Properties

<details>
<summary><strong>p_bStaReady</strong></summary>

```st
PROPERTY p_bStaReady
```

</details>

<details>
<summary><strong>p_bStaRunningFwd</strong></summary>

```st
PROPERTY p_bStaRunningFwd
```

</details>

<details>
<summary><strong>p_bStaRunningRev</strong></summary>

```st
PROPERTY p_bStaRunningRev
```

</details>

<details>
<summary><strong>p_bStaStandstill</strong></summary>

```st
PROPERTY p_bStaStandstill
```

</details>

