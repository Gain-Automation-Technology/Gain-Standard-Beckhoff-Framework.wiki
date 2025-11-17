
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcShortestStopPosition.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcShortestStopPosition.TcPOU)

# F_fCalcShortestStopPosition (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class F_fCalcShortestStopPosition {
        +i_fActualSpeed : LREAL
        +i_fActualAcceleration : LREAL
        +i_fActualPosition : LREAL
        +i_fDeceleration : LREAL
        +i_fJerk : LREAL
        +i_fTolerance : LREAL
        +s_fCalculatedStopDistance : LREAL
        +s_fCalculatedStopTime : LREAL
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_fActualAcceleration | Input | LREAL | F_fCalcShortestStopPosition |  |
| i_fActualPosition | Input | LREAL | F_fCalcShortestStopPosition | Actual position |
| i_fActualSpeed | Input | LREAL | F_fCalcShortestStopPosition | Actual speed, must be constant |
| i_fDeceleration | Input | LREAL | F_fCalcShortestStopPosition | Deceleration [>0] |
| i_fJerk | Input | LREAL | F_fCalcShortestStopPosition | Jerk [>0] |
| i_fTolerance | Input | LREAL | F_fCalcShortestStopPosition | Extra tolerance to avoid moving backwards |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_fActualSpeed` | `LREAL` | Actual speed, must be constant |
| `i_fActualAcceleration` | `LREAL` |  |
| `i_fActualPosition` | `LREAL` | Actual position |
| `i_fDeceleration` | `LREAL` | Deceleration [>0] |
| `i_fJerk` | `LREAL` | Jerk [>0] |
| `i_fTolerance` | `LREAL` | Extra tolerance to avoid moving backwards |



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fCalculatedStopDistance` | `LREAL` |  |
| `s_fCalculatedStopTime` | `LREAL` |  |



