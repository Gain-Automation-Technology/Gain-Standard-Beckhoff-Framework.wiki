
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcShortestModuloStopPosition.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcShortestModuloStopPosition.TcPOU)

# F_fCalcShortestModuloStopPosition (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class F_fCalcShortestModuloStopPosition {
        +i_fActualSpeed : LREAL
        +i_fActualAcceleration : LREAL
        +i_fActualPosition : LREAL
        +i_fDeceleration : LREAL
        +i_fJerk : LREAL
        +i_fModuloFactor : LREAL
        +i_fTimeDelay : LREAL
        +s_fCalculatedTolerance : LREAL
        +s_fCalculatedStopPosition : LREAL
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_fActualAcceleration | Input | LREAL | F_fCalcShortestModuloStopPosition |  |
| i_fActualPosition | Input | LREAL | F_fCalcShortestModuloStopPosition | Actual position |
| i_fActualSpeed | Input | LREAL | F_fCalcShortestModuloStopPosition | Actual speed, must be constant |
| i_fDeceleration | Input | LREAL | F_fCalcShortestModuloStopPosition | Deceleration [>0] |
| i_fJerk | Input | LREAL | F_fCalcShortestModuloStopPosition | Jerk [>0] |
| i_fModuloFactor | Input | LREAL | F_fCalcShortestModuloStopPosition | Modulo factor of the axis |
| i_fTimeDelay | Input | LREAL | F_fCalcShortestModuloStopPosition | Extra tolerance to avoid moving backwards by timing difference |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_fActualSpeed` | `LREAL` | Actual speed, must be constant |
| `i_fActualAcceleration` | `LREAL` |  |
| `i_fActualPosition` | `LREAL` | Actual position |
| `i_fDeceleration` | `LREAL` | Deceleration [>0] |
| `i_fJerk` | `LREAL` | Jerk [>0] |
| `i_fModuloFactor` | `LREAL` | Modulo factor of the axis |
| `i_fTimeDelay` | `LREAL` | Extra tolerance to avoid moving backwards by timing difference |



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fCalculatedTolerance` | `LREAL` | Calculated tolerance for timing difference (50ms compensation for 5ms task = 1/3 gap) |
| `s_fCalculatedStopPosition` | `LREAL` |  |



