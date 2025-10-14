# F_stMulMatrix13_33 (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Math Matrix/F_stMulMatrix13_33.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc Math Matrix/F_stMulMatrix13_33.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)

## Class Diagram

```mermaid
classDiagram
    class F_stMulMatrix13_33 {
        +i_stMatrix13: ST_3DPoint
        +i_afMatrix33: ARRAY[1..3] OF ARRAY[1..3] OF LREAL
    }
```


## Related Components

This POU uses the following components:- `ST_3DPoint`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stMatrix13` |[ST_3DPoint](ST_3DPoint-%28DUT%29-GBL)| `` |  |
| `i_afMatrix33` |`ARRAY[1..3] OF ARRAY[1..3] OF LREAL`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_afTempIn` |`ARRAY[1..3] OF LREAL`| `` |  |
| `s_afTempOut` |`ARRAY[1..3] OF LREAL`| `` |  |
| `s_nLoop1` |`INT`| `` |  |
| `s_nLoop2` |`INT`| `` |  |


