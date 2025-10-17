[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Math/F_CalcCubicEquation.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Math/F_CalcCubicEquation.TcPOU)

# F_CalcCubicEquation (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_CalcCubicEquation {
        +i_fa
        +i_fb
        +i_fc
        +i_fd
        +q_stx
        +q_stx2
        +q_stx3
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_fa` |`LREAL`| Input |  |
| `i_fb` |`LREAL`| Input |  |
| `i_fc` |`LREAL`| Input |  |
| `i_fd` |`LREAL`| Input |  |
| `q_stx` |`ST_ComplexValue`| Output |  |
| `q_stx2` |`ST_ComplexValue`| Output |  |
| `q_stx3` |`ST_ComplexValue`| Output |  |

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
| `q_stx` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |
| `q_stx2` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |
| `q_stx3` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |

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
