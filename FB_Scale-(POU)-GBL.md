

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_Scale (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Filters/FB_Scale.TcPOU](GBL/POUs/5_Auxiliary/Filters/FB_Scale.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Methods](#methods)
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
    }

    class FB_Base {
    }

    FB_Scale --|> FB_Base : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_Scale | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fRawValue` | `LREAL` | `` | Raw/Un-scaled value of analogue input in engineering units |
| `i_fRawMinValue` | `LREAL` | `` | Min value of input |
| `i_fRawMaxValue` | `LREAL` | `` | Max value of input |
| `i_fScaledMinValue` | `LREAL` | `` | Min value of output |
| `i_fScaledMaxValue` | `LREAL` | `` | Max value of output |
| `i_bCfgLimitValToMinMax` | `BOOL` | `TRUE` | Limit the scaled value to the min max scaled value |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_fOutputValue` | `LREAL` | `` | Scaled value output |



## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
