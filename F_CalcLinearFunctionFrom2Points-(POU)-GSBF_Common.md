[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# F_CalcLinearFunctionFrom2Points (FUNCTION)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcLinearFunctionFrom2Points.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcLinearFunctionFrom2Points.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_fx1` | Input | `LREAL` | |  |
| `i_fy1` | Input | `LREAL` | |  |
| `i_fx2` | Input | `LREAL` | |  |
| `i_fy2` | Input | `LREAL` | |  |
| `q_fa` | Output | `LREAL` | |  |
| `q_fb` | Output | `LREAL` | |  |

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
