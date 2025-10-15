# FB_FilterRunningAverage (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Filters/FB_FilterRunningAverage.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Filters/FB_FilterRunningAverage.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)

## Class Diagram

```mermaid
classDiagram
    class FB_FilterRunningAverage {
        +i_fValue: LREAL
        +i_tmFilterTime: TIME
        +q_fValueFiltered: LREAL
    }
```



## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fValue` |`LREAL`| `` | Unfiltered input value |
| `i_tmFilterTime` |`TIME`| `` | Filtertime in ms |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_fValueFiltered` |`LREAL`| `` | Filtered output value |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fFilterFactor` |`LREAL`| `` | filter factor |
| `s_fCalcValueF` |`LREAL`| `` | filtered value while calculating |


