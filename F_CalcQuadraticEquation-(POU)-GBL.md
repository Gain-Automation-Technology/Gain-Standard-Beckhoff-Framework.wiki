
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc%20Math/F_CalcQuadraticEquation.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Math/F_CalcQuadraticEquation.TcPOU)

# F_CalcQuadraticEquation (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)
## Class Diagram

```mermaid
classDiagram
    class F_CalcQuadraticEquation {
        +i_fa : LREAL
        +i_fb : LREAL
        +i_fc : LREAL
        +q_stx : ST_ComplexValue
        +q_stx2 : ST_ComplexValue
        +s_fa : LREAL
        +s_fb : LREAL
        +s_fc : LREAL
        +s_fdisc : LREAL
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_fa | Input | LREAL | F_CalcQuadraticEquation |  |
| i_fb | Input | LREAL | F_CalcQuadraticEquation |  |
| i_fc | Input | LREAL | F_CalcQuadraticEquation |  |
| [q_stx](ST_ComplexValue-%28DUT%29-GBL) | Output | ST_ComplexValue | F_CalcQuadraticEquation |  |
| [q_stx2](ST_ComplexValue-%28DUT%29-GBL) | Output | ST_ComplexValue | F_CalcQuadraticEquation |  |


## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fa` | `LREAL` | `` |  |
| `i_fb` | `LREAL` | `` |  |
| `i_fc` | `LREAL` | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stx` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |
| `q_stx2` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |



