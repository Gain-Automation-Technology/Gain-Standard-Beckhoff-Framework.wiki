
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc%20Math/F_CalcLinearEquation.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Math/F_CalcLinearEquation.TcPOU)

# F_CalcLinearEquation (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)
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
| [q_stx](ST_ComplexValue-%28DUT%29-GBL) | Output | ST_ComplexValue | F_CalcLinearEquation |  |


## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fa` | `LREAL` | `` |  |
| `i_fb` | `LREAL` | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stx` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |



