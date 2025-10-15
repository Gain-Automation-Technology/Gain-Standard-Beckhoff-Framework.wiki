# FB_FilterShifting_SinglePulse (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Filters/FB_FilterShifting_SinglePulse.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Filters/FB_FilterShifting_SinglePulse.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)

## Class Diagram

```mermaid
classDiagram
    class FB_FilterShifting_SinglePulse {
        +i_bValue: BOOL
        +i_tmShift: TIME
        +q_bValueFiltered: BOOL
    }
```



## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bValue` |`BOOL`| `` | Unfiltered input value |
| `i_tmShift` |`TIME`| `` | Signal shift time |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bValueFiltered` |`BOOL`| `` | Filtered output value |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bValueShiftPrev` |`BOOL`| `` |  |
| `s_nActTime` |`ULINT`| `` |  |
| `s_nShiftTimeStart` |`ULINT`| `` |  |
| `s_nShiftTimeEnd` |`ULINT`| `` |  |


