
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PID/FB_PidController.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PID/FB_PidController.TcPOU)


# FB_PidController (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

PID Controller.

## Class Diagram
```mermaid
classDiagram
    class FB_PidController {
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
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_Base {
    }

    FB_PidController --|> FB_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bEnable` | `BOOL` |  | Enable |
| `i_fMinOutputValue` | `LREAL` |  | Minimal limit for output value |
| `i_fMaxOutputValue` | `LREAL` |  | Maximum limit for output value |
| `i_fOutputOffsetValue` | `LREAL` |  | Output offset |
| `i_fSetpoint` | `LREAL` |  | Setpoint value, target value |
| `i_fProcesValue` | `LREAL` |  | Proces value, actual value |
| `i_fDeadbandWidthSetpointRatio` | `LREAL` |  | ratio : 1.0 = 100% , 0.0 = 0% |
| `i_fKp` | `LREAL` |  | Proportional gain constant |
| `i_fKi` | `LREAL` |  | Integral gain constant |
| `i_fKd` | `LREAL` |  | Derivative gain constant |
| `i_tmDt` | `TIME` |  | PID cycle time |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_fStaOutput` | `LREAL` |  | Output value |
| `q_fErrorValue` | `LREAL` |  | Error value |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
