
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterOnOffDelay.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterOnOffDelay.TcPOU)

# FB_FilterOnOffDelay (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_FilterOnOffDelay {
        +i_bValue : BOOL
        +i_tmOnDelay : TIME
        +i_tmOffDelay : TIME
        +q_bValueFiltered : BOOL
        +s_tonOndelay : TON
        +s_tofOffDelay : TOF
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bValue | Input | BOOL | FB_FilterOnOffDelay | Unfiltered input value |
| i_tmOffDelay | Input | TIME | FB_FilterOnOffDelay | Delay time off |
| i_tmOnDelay | Input | TIME | FB_FilterOnOffDelay | Delay time on |
| q_bValueFiltered | Output | BOOL | FB_FilterOnOffDelay | Filtered output value |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bValue` | `BOOL` | Unfiltered input value |
| `i_tmOnDelay` | `TIME` | Delay time on |
| `i_tmOffDelay` | `TIME` | Delay time off |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bValueFiltered` | `BOOL` | Filtered output value |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_tonOndelay` | `TON` | on delay filter timer |
| `s_tofOffDelay` | `TOF` | off delay filter timer |



