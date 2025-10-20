
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_FilterOnOffDelay (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Filters/FB_FilterOnOffDelay.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Filters/FB_FilterOnOffDelay.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [Outputs](#outputs)

## Class Diagram

```mermaid
classDiagram
    class FB_FilterOnOffDelay {
        +i_bValue : BOOL
        +i_tmOnDelay : TIME
        +i_tmOffDelay : TIME
        +q_bValueFiltered : BOOL
    }
```



## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bValue` |`BOOL`| `` | Unfiltered input value |
| `i_tmOnDelay` |`TIME`| `` | Delay time on |
| `i_tmOffDelay` |`TIME`| `` | Delay time off |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bValueFiltered` |`BOOL`| `` | Filtered output value |


