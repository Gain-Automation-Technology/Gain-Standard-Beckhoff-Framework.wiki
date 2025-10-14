# CM_Valve (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/CM_Valve.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/CM_Valve.TcPOU)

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
    class CM_Valve {
        +i_stConfig: ST_CM_Valve_Config
        +q_bStaOn: BOOL
        +q_bStaOff: BOOL
        +q_bStaPosUnknown: BOOL
        +m_ForceOff()
        +m_ForceOn()
        +m_Main()
        +m_Off()
        +m_On()
        +m_Release()
        +m_StatisticsReset()
        +m_AddHmi(): BOOL
        +p_abStaFeedbackOff
        +p_abStaFeedbackOn
        +p_bStaEnable
    }

    class FB_CM_Base {
    }

    CM_Valve --|> FB_CM_Base : extends

    class ITF_CM_Valve {
        <<interface>>
    }

    CM_Valve ..|> ITF_CM_Valve : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base](FB_CM_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Valve`

## Related Components

This POU uses the following components:- `FB_AlarmHandler`- `FB_DigitalOutput`- `ST_CM_Valve_Config`- `ST_CM_Valve_Statistics`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` |[ST_CM_Valve_Config](ST_CM_Valve_Config-%28DUT%29-GBL)| `` | Reference to config struct for CM_Valve |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaOn` |`BOOL`| `` | Valve in ON position |
| `q_bStaOff` |`BOOL`| `` | Valve in OFF position |
| `q_bStaPosUnknown` |`BOOL`| `` | Valve in unknown position |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCmdOn` |`BOOL`| `` | Command to go to ON position |
| `s_bCmdOff` |`BOOL`| `` | Command to go to OFF position |
| `s_bStaEnabled` |`BOOL`| `` | Valve is enabled |
| `s_bStaOn` |`BOOL`| `` | Valve in ON position |
| `s_bStaOff` |`BOOL`| `` | Valve in OFF position |
| `s_bStaReleased` |`BOOL`| `` | Valve in released/unknown position |
| `s_bStaForce_On` |`BOOL`| `` | Force valve into a ON/OFF postion |
| `s_bActForce_State` |`BOOL`| `` | Force state cmd |
| `s_fbAlmOn` |`FB_AlarmHandler`| `` | Time-out while moving to On position |
| `s_fbAlmOff` |`FB_AlarmHandler`| `` | Time-out while moving to Off position |
| `s_fbAlmBothOn` |`FB_AlarmHandler`| `` | both feedback inputs active at the same Time for Off and On |
| `s_afbDtFeedbackOn` |`ARRAY[1..Param_Machine.c_nCmValve_MaxNrOfFeedbacks] OF FB_DigitalInput`| `` | detect feedback ON |
| `s_afbDtFeedbackOff` |`ARRAY[1..Param_Machine.c_nCmValve_MaxNrOfFeedbacks] OF FB_DigitalInput`| `` | detect feedback OFF |
| `s_fbVvOn` |`FB_DigitalOutput`| `` | output control direction ON |
| `s_fbVvOff` |`FB_DigitalOutput`| `` | output control direction OFF |
| `s_tonSimFeedbackOn` |`TON`| `` | simulation timer for ON position (with no feedback) |
| `s_tonSimFeedbackOff` |`TON`| `` | simulation timer for OFF position (with no feedback) |
| `s_stStatistics` |[ST_CM_Valve_Statistics](ST_CM_Valve_Statistics-%28DUT%29-GBL)| `` | Statistics |
| `s_nIndex` |`INT`| `` | For Loop index |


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
<summary><strong>m_ForceOff</strong></summary>

Turn forcing the valve off.
Returns TRUE when forcing is turned OFF

</details>

<details>
<summary><strong>m_ForceOn</strong></summary>

Turn forcing the valve on, give as input whether the valve has to be forced on(1) or off (0). 
Returns TRUE when forcing is turned ON

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bState` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the Control Module.

</details>

<details>
<summary><strong>m_Off</strong></summary>

Switch the valve off. 
Returns TRUE if Valvue is in OFF position

</details>

<details>
<summary><strong>m_On</strong></summary>

Switch the valve on. 
Returns TRUE IF Valvue is in ON position.

</details>

<details>
<summary><strong>m_Release</strong></summary>

Release the valve, the commands s_bCmdOn and s_bCmdOff will both be set to FALSE. 
 Returns TRUE if valve is in released or unknown position

</details>

<details>
<summary><strong>m_StatisticsReset</strong></summary>

Reset all statistics
Returns TRUE when reset is executed and done

</details>

## Properties

<details>
<summary><strong>p_abStaFeedbackOff</strong></summary>

```st
PROPERTY p_abStaFeedbackOff
```

</details>

<details>
<summary><strong>p_abStaFeedbackOn</strong></summary>

```st
PROPERTY p_abStaFeedbackOn
```

</details>

<details>
<summary><strong>p_bStaEnable</strong></summary>

```st
PROPERTY p_bStaEnable
```

</details>

<details>
<summary><strong>p_bStaPosOff</strong></summary>

```st
PROPERTY p_bStaPosOff
```

</details>

<details>
<summary><strong>p_bStaPosOn</strong></summary>

```st
PROPERTY p_bStaPosOn
```

</details>

<details>
<summary><strong>p_bStaPosReleased</strong></summary>

```st
PROPERTY p_bStaPosReleased
```

</details>

<details>
<summary><strong>p_bStaPosUnknown</strong></summary>

```st
PROPERTY p_bStaPosUnknown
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

