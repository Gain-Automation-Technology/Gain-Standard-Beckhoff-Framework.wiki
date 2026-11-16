
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcCubicEquation.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcCubicEquation.TcPOU)


# F_CalcCubicEquation (FUNCTION)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)

Solves x from formula ax3 + bx2 + cx + d = 0.<br>See https://www.easycalculation.com/algebra/cubic-equation.php.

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
    }
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_fa` | `LREAL` |  | Parameter a |
| `i_fb` | `LREAL` |  | Parameter b |
| `i_fc` | `LREAL` |  | Parameter c |
| `i_fd` | `LREAL` |  | Parameter d |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_stx` | `ST_ComplexValue` |  | X |
| `q_stx2` | `ST_ComplexValue` |  | X2 |
| `q_stx3` | `ST_ComplexValue` |  | X3 |








