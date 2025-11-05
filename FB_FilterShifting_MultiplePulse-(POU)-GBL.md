
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Filters/FB_FilterShifting_MultiplePulse.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Filters/FB_FilterShifting_MultiplePulse.TcPOU)

# FB_FilterShifting_MultiplePulse (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)
## Class Diagram

```mermaid
classDiagram
    class FB_FilterShifting_MultiplePulse {
        +i_bValue : BOOL
        +i_tmShift : TIME
        +i_bCmdResetError : BOOL
        +q_bValueFiltered : BOOL
        +q_bErrTooManyPulses : BOOL
        +s_bStaStartedSet : BOOL
        +s_bStaShiftValue : BOOL
        +s_nActTime : ULINT
        +s_nShiftTimeStart : ARRAY[0..c_nArraySize] OF ULINT
        +s_nShiftTimeEnd : ARRAY[0..c_nArraySize] OF ULINT
        +s_nShiftState : ARRAY[0..c_nArraySize] OF INT
        +s_nIndexSet : INT
        +s_nIndexRead : INT
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bCmdResetError | Input | BOOL | FB_FilterShifting_MultiplePulse | Reset errors |
| i_bValue | Input | BOOL | FB_FilterShifting_MultiplePulse | Unfiltered input value |
| i_tmShift | Input | TIME | FB_FilterShifting_MultiplePulse | Signal shift time |
| q_bErrTooManyPulses | Output | BOOL | FB_FilterShifting_MultiplePulse | More pulses detected than positions in array available. |
| q_bValueFiltered | Output | BOOL | FB_FilterShifting_MultiplePulse | Filtered output value |


## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bValue` | `BOOL` | `` | Unfiltered input value |
| `i_tmShift` | `TIME` | `` | Signal shift time |
| `i_bCmdResetError` | `BOOL` | `` | Reset errors |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bValueFiltered` | `BOOL` | `` | Filtered output value |
| `q_bErrTooManyPulses` | `BOOL` | `` | More pulses detected than positions in array available. |



