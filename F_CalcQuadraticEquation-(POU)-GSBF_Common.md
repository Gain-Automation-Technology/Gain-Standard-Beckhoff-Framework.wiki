[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# F_CalcQuadraticEquation (FUNCTION)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcQuadraticEquation.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcQuadraticEquation.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_fa` | Input | `LREAL` | |  |
| `i_fb` | Input | `LREAL` | |  |
| `i_fc` | Input | `LREAL` | |  |
| `q_stx` | Output | `ST_ComplexValue` | |  |
| `q_stx2` | Output | `ST_ComplexValue` | |  |

## Description

Solves x from formula ax2 + bx + c = 0. 
See https://en.wikipedia.org/wiki/Quadratic_equation

## Declaration

```st
(* Solves x from formula ax2 + bx + c = 0. 
See https://en.wikipedia.org/wiki/Quadratic_equation *)
FUNCTION F_CalcQuadraticEquation
VAR_INPUT
	i_fa	: LREAL;
	i_fb	: LREAL;
	i_fc	: LREAL;
END_VAR
VAR_OUTPUT
	q_stx	: ST_ComplexValue;
	q_stx2	: ST_ComplexValue;
END_VAR
VAR
	s_fa		: LREAL;
	s_fb		: LREAL;
	s_fc		: LREAL;
	s_fdisc		: LREAL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fa` | `LREAL` | `` |  |
| `i_fb` | `LREAL` | `` |  |
| `i_fc` | `LREAL` | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stx` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GSBF_Common) | `` |  |
| `q_stx2` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GSBF_Common) | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fa` | `LREAL` | `` |  |
| `s_fb` | `LREAL` | `` |  |
| `s_fc` | `LREAL` | `` |  |
| `s_fdisc` | `LREAL` | `` |  |
