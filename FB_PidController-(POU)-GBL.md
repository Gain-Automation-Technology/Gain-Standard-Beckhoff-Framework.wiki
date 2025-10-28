

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_PidController (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PID/FB_PidController.TcPOU](GBL/POUs/5_Auxiliary/PID/FB_PidController.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Methods](#methods)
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
    }

    class FB_Base {
    }

    FB_PidController --|> FB_Base : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_PidController | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bEnable` | `BOOL` | `` | Enable |
| `i_fMinOutputValue` | `LREAL` | `` | Minimal limit for output value |
| `i_fMaxOutputValue` | `LREAL` | `` | Maximum limit for output value |
| `i_fOutputOffsetValue` | `LREAL` | `` | Output offset |
| `i_fSetpoint` | `LREAL` | `` | Setpoint value, target value |
| `i_fProcesValue` | `LREAL` | `` | Proces value, actual value |
| `i_fDeadbandWidthSetpointRatio` | `LREAL` | `` | ratio : 1.0 = 100% , 0.0 = 0% |
| `i_fKp` | `LREAL` | `` | Proportional gain constant |
| `i_fKi` | `LREAL` | `` | Integral gain constant |
| `i_fKd` | `LREAL` | `` | Derivative gain constant |
| `i_tmDt` | `TIME` | `` | PID cycle time |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_fStaOutput` | `LREAL` | `` | Output value |
| `q_fErrorValue` | `LREAL` | `` | Error value |



## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
