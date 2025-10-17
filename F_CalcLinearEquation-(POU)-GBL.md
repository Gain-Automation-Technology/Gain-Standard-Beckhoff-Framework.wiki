[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Math/F_CalcLinearEquation.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Math/F_CalcLinearEquation.TcPOU)

# F_CalcLinearEquation (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_CalcLinearEquation {
        +i_fa
        +i_fb
        +q_stx
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_fa` |`LREAL`| Input |  |
| `i_fb` |`LREAL`| Input |  |
| `q_stx` |`ST_ComplexValue`| Output |  |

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
| `q_stx` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fa` | `LREAL` | `` |  |
| `s_fb` | `LREAL` | `` |  |
