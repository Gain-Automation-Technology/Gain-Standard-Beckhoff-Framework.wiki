
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcLinearEquation.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcLinearEquation.TcPOU)

# F_CalcLinearEquation (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class F_CalcLinearEquation {
        +i_fa : LREAL
        +i_fb : LREAL
        +q_stx : ST_ComplexValue
        +s_fa : LREAL
        +s_fb : LREAL
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_fa | Input | LREAL | F_CalcLinearEquation |  |
| i_fb | Input | LREAL | F_CalcLinearEquation |  |
| [q_stx](ST_ComplexValue-%28DUT%29-GSBF_Common) | Output | ST_ComplexValue | F_CalcLinearEquation |  |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_fa` | `LREAL` |  |
| `i_fb` | `LREAL` |  |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_stx` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GSBF_Common) |  |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fa` | `LREAL` |  |
| `s_fb` | `LREAL` |  |



