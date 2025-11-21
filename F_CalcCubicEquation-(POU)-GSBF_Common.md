[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# F_CalcCubicEquation (FUNCTION)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcCubicEquation.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math/F_CalcCubicEquation.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_fa` | Input | `LREAL` | |  |
| `i_fb` | Input | `LREAL` | |  |
| `i_fc` | Input | `LREAL` | |  |
| `i_fd` | Input | `LREAL` | |  |
| `q_stx` | Output | `ST_ComplexValue` | |  |
| `q_stx2` | Output | `ST_ComplexValue` | |  |
| `q_stx3` | Output | `ST_ComplexValue` | |  |

## Description

Solves x from formula ax3 + bx2 + cx + d = 0.
See https://www.easycalculation.com/algebra/cubic-equation.php.

## Declaration

```st
(* Solves x from formula ax3 + bx2 + cx + d = 0.
See https://www.easycalculation.com/algebra/cubic-equation.php. *)
FUNCTION F_CalcCubicEquation
VAR_INPUT
	i_fa	: LREAL;
	i_fb	: LREAL;
	i_fc	: LREAL;
	i_fd	: LREAL;
END_VAR
VAR_OUTPUT
	q_stx	: ST_ComplexValue;
	q_stx2	: ST_ComplexValue;
	q_stx3	: ST_ComplexValue;
END_VAR
VAR
	s_fa		: LREAL;
	s_fb		: LREAL;
	s_fc		: LREAL;
	s_fd		: LREAL;
	s_fdisc		: LREAL;
	s_fq		: LREAL;
	s_fr		: LREAL;
	s_fdum1		: LREAL;
	s_fs		: LREAL;
	s_ft		: LREAL;
	s_fterm1	: LREAL;
	s_fr13		: LREAL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fa` | `LREAL` | `` |  |
| `i_fb` | `LREAL` | `` |  |
| `i_fc` | `LREAL` | `` |  |
| `i_fd` | `LREAL` | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stx` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GSBF_Common) | `` |  |
| `q_stx2` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GSBF_Common) | `` |  |
| `q_stx3` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GSBF_Common) | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fa` | `LREAL` | `` |  |
| `s_fb` | `LREAL` | `` |  |
| `s_fc` | `LREAL` | `` |  |
| `s_fd` | `LREAL` | `` |  |
| `s_fdisc` | `LREAL` | `` |  |
| `s_fq` | `LREAL` | `` |  |
| `s_fr` | `LREAL` | `` |  |
| `s_fdum1` | `LREAL` | `` |  |
| `s_fs` | `LREAL` | `` |  |
| `s_ft` | `LREAL` | `` |  |
| `s_fterm1` | `LREAL` | `` |  |
| `s_fr13` | `LREAL` | `` |  |
