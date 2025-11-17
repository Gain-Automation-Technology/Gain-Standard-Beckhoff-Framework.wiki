
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcCubicEquation.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcCubicEquation.TcPOU)

# F_CalcCubicEquation (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class F_CalcCubicEquation {
        +i_fa : LREAL
        +i_fb : LREAL
        +i_fc : LREAL
        +i_fd : LREAL
        +q_stx : ST_ComplexValue
        +q_stx2 : ST_ComplexValue
        +q_stx3 : ST_ComplexValue
        +s_fa : LREAL
        +s_fb : LREAL
        +s_fc : LREAL
        +s_fd : LREAL
        +s_fdisc : LREAL
        +s_fq : LREAL
        +s_fr : LREAL
        +s_fdum1 : LREAL
        +s_fs : LREAL
        +s_ft : LREAL
        +s_fterm1 : LREAL
        +s_fr13 : LREAL
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_fa | Input | LREAL | F_CalcCubicEquation |  |
| i_fb | Input | LREAL | F_CalcCubicEquation |  |
| i_fc | Input | LREAL | F_CalcCubicEquation |  |
| i_fd | Input | LREAL | F_CalcCubicEquation |  |
| [q_stx](ST_ComplexValue-%28DUT%29-GSBF_Common) | Output | ST_ComplexValue | F_CalcCubicEquation |  |
| [q_stx2](ST_ComplexValue-%28DUT%29-GSBF_Common) | Output | ST_ComplexValue | F_CalcCubicEquation |  |
| [q_stx3](ST_ComplexValue-%28DUT%29-GSBF_Common) | Output | ST_ComplexValue | F_CalcCubicEquation |  |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_fa` | `LREAL` |  |
| `i_fb` | `LREAL` |  |
| `i_fc` | `LREAL` |  |
| `i_fd` | `LREAL` |  |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_stx` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GSBF_Common) |  |
| `q_stx2` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GSBF_Common) |  |
| `q_stx3` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GSBF_Common) |  |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fa` | `LREAL` |  |
| `s_fb` | `LREAL` |  |
| `s_fc` | `LREAL` |  |
| `s_fd` | `LREAL` |  |
| `s_fdisc` | `LREAL` |  |
| `s_fq` | `LREAL` |  |
| `s_fr` | `LREAL` |  |
| `s_fdum1` | `LREAL` |  |
| `s_fs` | `LREAL` |  |
| `s_ft` | `LREAL` |  |
| `s_fterm1` | `LREAL` |  |
| `s_fr13` | `LREAL` |  |



