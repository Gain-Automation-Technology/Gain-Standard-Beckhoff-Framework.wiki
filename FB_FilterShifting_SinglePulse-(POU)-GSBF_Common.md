
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterShifting_SinglePulse.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterShifting_SinglePulse.TcPOU)

# FB_FilterShifting_SinglePulse (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_FilterShifting_SinglePulse {
        +i_bValue : BOOL
        +i_tmShift : TIME
        +q_bValueFiltered : BOOL
        +s_bValueShiftPrev : BOOL
        +s_nActTime : ULINT
        +s_nShiftTimeStart : ULINT
        +s_nShiftTimeEnd : ULINT
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bValue | Input | BOOL | FB_FilterShifting_SinglePulse | Unfiltered input value |
| i_tmShift | Input | TIME | FB_FilterShifting_SinglePulse | Signal shift time |
| q_bValueFiltered | Output | BOOL | FB_FilterShifting_SinglePulse | Filtered output value |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bValue` | `BOOL` | Unfiltered input value |
| `i_tmShift` | `TIME` | Signal shift time |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bValueFiltered` | `BOOL` | Filtered output value |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_bValueShiftPrev` | `BOOL` |  |
| `s_nActTime` | `ULINT` |  |
| `s_nShiftTimeStart` | `ULINT` |  |
| `s_nShiftTimeEnd` | `ULINT` |  |



