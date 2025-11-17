
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PID/FB_PidController.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PID/FB_PidController.TcPOU)

# FB_PidController (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_PidController {
        +m_Main()
        +p_sInstancePath : FB_Base
        +i_bEnable : BOOL
        +i_fMinOutputValue : LREAL
        +i_fMaxOutputValue : LREAL
        +i_fOutputOffsetValue : LREAL
        +i_fSetpoint : LREAL
        +i_fProcesValue : LREAL
        +i_fDeadbandWidthSetpointRatio : LREAL
        +i_fKp : LREAL
        +i_fKi : LREAL
        +i_fKd : LREAL
        +i_tmDt : TIME
        +q_fStaOutput : LREAL
        +q_fErrorValue : LREAL
        +s_osrTrigger : R_TRIG
        +s_fErrorValue : LREAL
        +s_fErrorValuePrev : LREAL
        +s_fPartKP : LREAL
        +s_fPartKI : LREAL
        +s_fPartKD : LREAL
        +s_tmDt : TIME
        +s_fDt : LREAL
        +s_tonTrigger : TON
        +s_fCv : LREAL
        +s_fStaOutput : LREAL
    }

    class FB_Base {
    }

    FB_PidController --|> FB_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bEnable | Input | BOOL | FB_PidController | Enable |
| i_fDeadbandWidthSetpointRatio | Input | LREAL | FB_PidController | ratio : 1.0 = 100% , 0.0 = 0% |
| i_fKd | Input | LREAL | FB_PidController | Derivative gain constant |
| i_fKi | Input | LREAL | FB_PidController | Integral gain constant |
| i_fKp | Input | LREAL | FB_PidController | Proportional gain constant |
| i_fMaxOutputValue | Input | LREAL | FB_PidController | Maximum limit for output value |
| i_fMinOutputValue | Input | LREAL | FB_PidController | Minimal limit for output value |
| i_fOutputOffsetValue | Input | LREAL | FB_PidController | Output offset |
| i_fProcesValue | Input | LREAL | FB_PidController | Proces value, actual value |
| i_fSetpoint | Input | LREAL | FB_PidController | Setpoint value, target value |
| i_tmDt | Input | TIME | FB_PidController | PID cycle time |
| m_Main | Method |  | FB_PidController | Main method of the FB |
| q_fErrorValue | Output | LREAL | FB_PidController | Error value |
| q_fStaOutput | Output | LREAL | FB_PidController | Output value |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bEnable` | `BOOL` | Enable |
| `i_fMinOutputValue` | `LREAL` | Minimal limit for output value |
| `i_fMaxOutputValue` | `LREAL` | Maximum limit for output value |
| `i_fOutputOffsetValue` | `LREAL` | Output offset |
| `i_fSetpoint` | `LREAL` | Setpoint value, target value |
| `i_fProcesValue` | `LREAL` | Proces value, actual value |
| `i_fDeadbandWidthSetpointRatio` | `LREAL` | ratio : 1.0 = 100% , 0.0 = 0% |
| `i_fKp` | `LREAL` | Proportional gain constant |
| `i_fKi` | `LREAL` | Integral gain constant |
| `i_fKd` | `LREAL` | Derivative gain constant |
| `i_tmDt` | `TIME` | PID cycle time |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_fStaOutput` | `LREAL` | Output value |
| `q_fErrorValue` | `LREAL` | Error value |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_osrTrigger` | `R_TRIG` | One Shot |
| `s_fErrorValue` | `LREAL` |  |
| `s_fErrorValuePrev` | `LREAL` |  |
| `s_fPartKP` | `LREAL` | Calculated |
| `s_fPartKI` | `LREAL` |  |
| `s_fPartKD` | `LREAL` |  |
| `s_tmDt` | `TIME` |  |
| `s_fDt` | `LREAL` |  |
| `s_tonTrigger` | `TON` |  |
| `s_fCv` | `LREAL` |  |
| `s_fStaOutput` | `LREAL` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
