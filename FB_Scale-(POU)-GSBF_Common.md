
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Filters/FB_Scale.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Filters/FB_Scale.TcPOU)


# FB_Scale (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

The FunctionBlock FB_Scale is used to  linear scale a raw value to a scaled value.<br>The min/max value of the raw and scaled value is used for calculating the scale factor.<br>This scale factor is then used to calculate the output value.

## Class Diagram
```mermaid
classDiagram
    class FB_Scale {
        +i_fRawValue : LREAL
        +i_fRawMinValue : LREAL
        +i_fRawMaxValue : LREAL
        +i_fScaledMinValue : LREAL
        +i_fScaledMaxValue : LREAL
        +i_bCfgLimitValToMinMax : BOOL
        +q_fOutputValue : LREAL
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_Base {
    }

    FB_Scale --|> FB_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_fRawValue` | `LREAL` |  | Raw/Un-scaled value of analogue input in engineering units |
| `i_fRawMinValue` | `LREAL` |  | Min value of input |
| `i_fRawMaxValue` | `LREAL` |  | Max value of input |
| `i_fScaledMinValue` | `LREAL` |  | Min value of output |
| `i_fScaledMaxValue` | `LREAL` |  | Max value of output |
| `i_bCfgLimitValToMinMax` | `BOOL` |  | Limit the scaled value to the min max scaled value |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_fOutputValue` | `LREAL` |  | Scaled value output |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
