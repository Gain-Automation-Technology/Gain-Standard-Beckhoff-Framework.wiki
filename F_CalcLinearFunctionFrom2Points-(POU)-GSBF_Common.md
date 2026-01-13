
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcLinearFunctionFrom2Points.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcLinearFunctionFrom2Points.TcPOU)


# F_CalcLinearFunctionFrom2Points (FUNCTION)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)

Solves a and b from formula y = ax + b. <br>Inputs x1,y1 and x2,y2.

## Class Diagram
```mermaid
classDiagram
    class F_CalcLinearFunctionFrom2Points {
        +i_fx1 : LREAL
        +i_fy1 : LREAL
        +i_fx2 : LREAL
        +i_fy2 : LREAL
        +q_fa : LREAL
        +q_fb : LREAL
    }
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_fx1` | `LREAL` |  | X1 |
| `i_fy1` | `LREAL` |  | Y1 |
| `i_fx2` | `LREAL` |  | X2 |
| `i_fy2` | `LREAL` |  | Y2 |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_fa` | `LREAL` |  | Parameter a |
| `q_fb` | `LREAL` |  | Parameter b |








