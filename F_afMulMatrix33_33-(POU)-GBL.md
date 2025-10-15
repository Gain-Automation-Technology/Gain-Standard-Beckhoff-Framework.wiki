# F_afMulMatrix33_33 (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Math Matrix/F_afMulMatrix33_33.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc Math Matrix/F_afMulMatrix33_33.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)

## Class Diagram

```mermaid
classDiagram
    class F_afMulMatrix33_33 {
        +i_afMatrix1: ARRAY[1..3] OF ARRAY[1..3] OF LREAL
        +i_afMatrix2: ARRAY[1..3] OF ARRAY[1..3] OF LREAL
    }
```



## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_afMatrix1` |`ARRAY[1..3] OF ARRAY[1..3] OF LREAL`| `` |  |
| `i_afMatrix2` |`ARRAY[1..3] OF ARRAY[1..3] OF LREAL`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_afTempOut` |`ARRAY[1..3] OF ARRAY[1..3] OF LREAL`| `` |  |
| `s_nLoop1` |`INT`| `` |  |
| `s_nLoop2` |`INT`| `` |  |
| `s_nLoop3` |`INT`| `` |  |


