[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# F_CalcLinearEquation (FUNCTION)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcLinearEquation.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcLinearEquation.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_fa` | Input | `LREAL` | |  |
| `i_fb` | Input | `LREAL` | |  |
| `q_stx` | Output | `ST_ComplexValue` | |  |

## Description

Solve x from formula ax + b = 0.
See https://www.easycalculation.com/maths-dictionary/linear_equation.html

## Declaration

```st
(* Solve x from formula ax + b = 0.
See https://www.easycalculation.com/maths-dictionary/linear_equation.html *)
FUNCTION F_CalcLinearEquation
VAR_INPUT
	i_fa	: LREAL;
	i_fb	: LREAL;
END_VAR
VAR_OUTPUT
	q_stx	: ST_ComplexValue;
END_VAR
VAR
	s_fa	: LREAL;
	s_fb	: LREAL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fa` | `LREAL` | `` |  |
| `i_fb` | `LREAL` | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stx` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GSBF_Common) | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fa` | `LREAL` | `` |  |
| `s_fb` | `LREAL` | `` |  |
