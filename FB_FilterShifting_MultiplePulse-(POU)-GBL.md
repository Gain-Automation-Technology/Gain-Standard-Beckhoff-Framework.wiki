
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_FilterShifting_MultiplePulse (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Filters/FB_FilterShifting_MultiplePulse.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Filters/FB_FilterShifting_MultiplePulse.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [Outputs](#outputs)

## Class Diagram

```mermaid
classDiagram
    class FB_FilterShifting_MultiplePulse {
        +i_bValue : BOOL
        +i_tmShift : TIME
        +i_bCmdResetError : BOOL
        +q_bValueFiltered : BOOL
        +q_bErrTooManyPulses : BOOL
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


