
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterRunningAverage.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterRunningAverage.TcPOU)

# FB_FilterRunningAverage (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)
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

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_fValue` | `LREAL` | Unfiltered input value |
| `i_tmFilterTime` | `TIME` | Filtertime in ms |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_fValueFiltered` | `LREAL` | Filtered output value |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fFilterFactor` | `LREAL` | filter factor |
| `s_fCalcValueF` | `LREAL` | filtered value while calculating |



