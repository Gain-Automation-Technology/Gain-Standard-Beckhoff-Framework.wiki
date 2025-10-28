

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_FilterShifting_MultiplePulse (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Filters/FB_FilterShifting_MultiplePulse.TcPOU](GBL/POUs/5_Auxiliary/Filters/FB_FilterShifting_MultiplePulse.TcPOU)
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
    }
```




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



