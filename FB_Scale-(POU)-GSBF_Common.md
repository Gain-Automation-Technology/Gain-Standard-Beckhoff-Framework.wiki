
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Filters/FB_Scale.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Filters/FB_Scale.TcPOU)

# FB_Scale (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_Scale {
        +m_Main()
        +p_sInstancePath : FB_Base
        +i_fRawValue : LREAL
        +i_fRawMinValue : LREAL
        +i_fRawMaxValue : LREAL
        +i_fScaledMinValue : LREAL
        +i_fScaledMaxValue : LREAL
        +i_bCfgLimitValToMinMax : BOOL
        +q_fOutputValue : LREAL
        +s_fScaleFactor : LREAL
    }

    class FB_Base {
    }

    FB_Scale --|> FB_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bCfgLimitValToMinMax | Input | BOOL | FB_Scale | Limit the scaled value to the min max scaled value |
| i_fRawMaxValue | Input | LREAL | FB_Scale | Max value of input |
| i_fRawMinValue | Input | LREAL | FB_Scale | Min value of input |
| i_fRawValue | Input | LREAL | FB_Scale | Raw/Un-scaled value of analogue input in engineering units |
| i_fScaledMaxValue | Input | LREAL | FB_Scale | Max value of output |
| i_fScaledMinValue | Input | LREAL | FB_Scale | Min value of output |
| m_Main | Method |  | FB_Scale | Main method of the FB |
| q_fOutputValue | Output | LREAL | FB_Scale | Scaled value output |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_fRawValue` | `LREAL` | Raw/Un-scaled value of analogue input in engineering units |
| `i_fRawMinValue` | `LREAL` | Min value of input |
| `i_fRawMaxValue` | `LREAL` | Max value of input |
| `i_fScaledMinValue` | `LREAL` | Min value of output |
| `i_fScaledMaxValue` | `LREAL` | Max value of output |
| `i_bCfgLimitValToMinMax` | `BOOL` | Limit the scaled value to the min max scaled value |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_fOutputValue` | `LREAL` | Scaled value output |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fScaleFactor` | `LREAL` | local |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
