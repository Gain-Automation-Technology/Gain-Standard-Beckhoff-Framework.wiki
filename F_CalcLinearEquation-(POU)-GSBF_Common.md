
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcLinearEquation.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcLinearEquation.TcPOU)


# F_CalcLinearEquation (FUNCTION)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)

Solve x from formula ax + b = 0.<br>See https://www.easycalculation.com/maths-dictionary/linear_equation.html

## Class Diagram
```mermaid
classDiagram
    class F_CalcLinearEquation {
        +i_fa : LREAL
        +i_fb : LREAL
        +q_stx : ST_ComplexValue
    }
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_fa` | `LREAL` |  | Parameter a |
| `i_fb` | `LREAL` |  | Parameter b |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_stx` | `ST_ComplexValue` |  | X |








