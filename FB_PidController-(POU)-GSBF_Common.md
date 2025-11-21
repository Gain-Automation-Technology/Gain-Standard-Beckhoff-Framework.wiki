
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PID/FB_PidController.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PID/FB_PidController.TcPOU)


# FB_PidController (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

PID Controller.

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








## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
