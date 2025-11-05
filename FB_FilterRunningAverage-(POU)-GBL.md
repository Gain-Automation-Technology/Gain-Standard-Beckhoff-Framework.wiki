
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Filters/FB_FilterRunningAverage.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Filters/FB_FilterRunningAverage.TcPOU)

# FB_FilterRunningAverage (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)
## Class Diagram

```mermaid
classDiagram
    class FB_FilterRunningAverage {
        +i_fValue : LREAL
        +i_tmFilterTime : TIME
        +q_fValueFiltered : LREAL
        +s_fFilterFactor : LREAL
        +s_fCalcValueF : LREAL
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_fValue | Input | LREAL | FB_FilterRunningAverage | Unfiltered input value |
| i_tmFilterTime | Input | TIME | FB_FilterRunningAverage | Filtertime in ms |
| q_fValueFiltered | Output | LREAL | FB_FilterRunningAverage | Filtered output value |


## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fValue` | `LREAL` | `` | Unfiltered input value |
| `i_tmFilterTime` | `TIME` | `` | Filtertime in ms |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_fValueFiltered` | `LREAL` | `` | Filtered output value |



