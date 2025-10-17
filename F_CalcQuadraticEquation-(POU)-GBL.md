[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Math/F_CalcQuadraticEquation.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Math/F_CalcQuadraticEquation.TcPOU)

# F_CalcQuadraticEquation (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_CalcQuadraticEquation {
        +i_fa
        +i_fb
        +i_fc
        +q_stx
        +q_stx2
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_fa` |`LREAL`| Input |  |
| `i_fb` |`LREAL`| Input |  |
| `i_fc` |`LREAL`| Input |  |
| `q_stx` |`ST_ComplexValue`| Output |  |
| `q_stx2` |`ST_ComplexValue`| Output |  |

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
| `q_stx` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |
| `q_stx2` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fa` | `LREAL` | `` |  |
| `s_fb` | `LREAL` | `` |  |
| `s_fc` | `LREAL` | `` |  |
| `s_fdisc` | `LREAL` | `` |  |
