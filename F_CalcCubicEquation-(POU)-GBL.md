# F_CalcCubicEquation (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Math/F_CalcCubicEquation.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc Math/F_CalcCubicEquation.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)

## Class Diagram

```mermaid
classDiagram
    class F_CalcCubicEquation {
        +i_fa: LREAL
        +i_fb: LREAL
        +i_fc: LREAL
        +i_fd: LREAL
        +q_stx: ST_ComplexValue
        +q_stx2: ST_ComplexValue
        +q_stx3: ST_ComplexValue
    }
```



## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fa` |`LREAL`| `` |  |
| `i_fb` |`LREAL`| `` |  |
| `i_fc` |`LREAL`| `` |  |
| `i_fd` |`LREAL`| `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stx` |[ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL)| `` |  |
| `q_stx2` |[ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL)| `` |  |
| `q_stx3` |[ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL)| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fa` |`LREAL`| `` |  |
| `s_fb` |`LREAL`| `` |  |
| `s_fc` |`LREAL`| `` |  |
| `s_fd` |`LREAL`| `` |  |
| `s_fdisc` |`LREAL`| `` |  |
| `s_fq` |`LREAL`| `` |  |
| `s_fr` |`LREAL`| `` |  |
| `s_fdum1` |`LREAL`| `` |  |
| `s_fs` |`LREAL`| `` |  |
| `s_ft` |`LREAL`| `` |  |
| `s_fterm1` |`LREAL`| `` |  |
| `s_fr13` |`LREAL`| `` |  |


