
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterRunningAverage.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterRunningAverage.TcPOU)


# FB_FilterRunningAverage (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)

Filter the value by as running average. See [Wikipedia](https://en.wikipedia.org/wiki/Moving_average) for more information

## Class Diagram
```mermaid
classDiagram
    class FB_FilterRunningAverage {
        +i_fValue : LREAL
        +i_tmFilterTime : TIME
        +q_fValueFiltered : LREAL
    }
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_fValue` | `LREAL` |  | Unfiltered input value |
| `i_tmFilterTime` | `TIME` |  | Filtertime in ms |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_fValueFiltered` | `LREAL` |  | Filtered output value |






