# FB_PidController (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PID/FB_PidController.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/PID/FB_PidController.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_PidController {
        +i_bEnable: BOOL
        +i_fMinOutputValue: LREAL
        +i_fMaxOutputValue: LREAL
        +i_fOutputOffsetValue: LREAL
        +i_fSetpoint: LREAL
        +i_fProcesValue: LREAL
        +i_fDeadbandWidthSetpointRatio: LREAL
        +i_fKp: LREAL
        +i_fKi: LREAL
        +i_fKd: LREAL
        +i_tmDt: TIME
        +q_fStaOutput: LREAL
        +q_fErrorValue: LREAL
        +m_Main()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_PidController --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —
# !

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bEnable` |`BOOL`| `` | Enable |
| `i_fMinOutputValue` |`LREAL`| `` | Minimal limit for output value |
| `i_fMaxOutputValue` |`LREAL`| `` | Maximum limit for output value |
| `i_fOutputOffsetValue` |`LREAL`| `` | Output offset |
| `i_fSetpoint` |`LREAL`| `` | Setpoint value, target value |
| `i_fProcesValue` |`LREAL`| `` | Proces value, actual value |
| `i_fDeadbandWidthSetpointRatio` |`LREAL`| `` | ratio : 1.0 = 100% , 0.0 = 0% |
| `i_fKp` |`LREAL`| `` | Proportional gain constant |
| `i_fKi` |`LREAL`| `` | Integral gain constant |
| `i_fKd` |`LREAL`| `` | Derivative gain constant |
| `i_tmDt` |`TIME`| `` | PID cycle time |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_fStaOutput` |`LREAL`| `` | Output value |
| `q_fErrorValue` |`LREAL`| `` | Error value |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_osrTrigger` |`R_TRIG`| `` | One Shot |
| `s_fErrorValue` |`LREAL`| `` |  |
| `s_fErrorValuePrev` |`LREAL`| `` |  |
| `s_fPartKP` |`LREAL`| `` | Calculated |
| `s_fPartKI` |`LREAL`| `` |  |
| `s_fPartKD` |`LREAL`| `` |  |
| `s_tmDt` |`TIME`| `` |  |
| `s_fDt` |`LREAL`| `` |  |
| `s_tonTrigger` |`TON`| `` |  |
| `s_fCv` |`LREAL`| `` |  |
| `s_fStaOutput` |`LREAL`| `` |  |


## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

