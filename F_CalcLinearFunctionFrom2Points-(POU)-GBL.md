[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Math/F_CalcLinearFunctionFrom2Points.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc Math/F_CalcLinearFunctionFrom2Points.TcPOU)

# F_CalcLinearFunctionFrom2Points (FUNCTION)

## Description

Solves a and b from formula y = ax + b. 
Inputs x1,y1 and x2,y2.

## Declaration

```st
(* Solves a and b from formula y = ax + b. 
Inputs x1,y1 and x2,y2. *)
FUNCTION F_CalcLinearFunctionFrom2Points
VAR_INPUT
	i_fx1	: LREAL;
	i_fy1	: LREAL;
	i_fx2	: LREAL;
	i_fy2	: LREAL;
END_VAR
VAR_OUTPUT
	q_fa	: LREAL;
	q_fb	: LREAL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fx1` | `LREAL` | `` |  |
| `i_fy1` | `LREAL` | `` |  |
| `i_fx2` | `LREAL` | `` |  |
| `i_fy2` | `LREAL` | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_fa` | `LREAL` | `` |  |
| `q_fb` | `LREAL` | `` |  |
