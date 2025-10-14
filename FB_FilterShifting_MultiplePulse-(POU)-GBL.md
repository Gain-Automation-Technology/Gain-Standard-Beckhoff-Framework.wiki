# FB_FilterShifting_MultiplePulse (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Filters/FB_FilterShifting_MultiplePulse.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Filters/FB_FilterShifting_MultiplePulse.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)

## Class Diagram

```mermaid
classDiagram
    class FB_FilterShifting_MultiplePulse {
        +i_bValue: BOOL
        +i_tmShift: TIME
        +i_bCmdResetError: BOOL
        +q_bValueFiltered: BOOL
        +q_bErrTooManyPulses: BOOL
        -c_nArraySize: INT
    }
```



## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bValue` |`BOOL`| `` | Unfiltered input value |
| `i_tmShift` |`TIME`| `` | Signal shift time |
| `i_bCmdResetError` |`BOOL`| `` | Reset errors |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bValueFiltered` |`BOOL`| `` | Filtered output value |
| `q_bErrTooManyPulses` |`BOOL`| `` | More pulses detected than positions in array available. |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bStaStartedSet` |`BOOL`| `` |  |
| `s_bStaShiftValue` |`BOOL`| `` |  |
| `s_nActTime` |`ULINT`| `` |  |
| `s_nShiftTimeStart` |`ARRAY[0..c_nArraySize] OF ULINT`| `` |  |
| `s_nShiftTimeEnd` |`ARRAY[0..c_nArraySize] OF ULINT`| `` |  |
| `s_nShiftState` |`ARRAY[0..c_nArraySize] OF INT`| `` | 0= Unknown, 1= Not Executed, 2= Busy, 3= Done |
| `s_nIndexSet` |`INT`| `` | Index for setting values in arrays |
| `s_nIndexRead` |`INT`| `` | Index for reading values in arrays |
| `c_nArraySize` |`INT`| `10` |  |


