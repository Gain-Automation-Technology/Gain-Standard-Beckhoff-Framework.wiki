
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcShortestModuloStopPosition.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcShortestModuloStopPosition.TcPOU)

# F_fCalcShortestModuloStopPosition (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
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

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fActualSpeed` | `LREAL` | `` | Actual speed, must be constant |
| `i_fActualAcceleration` | `LREAL` | `` |  |
| `i_fActualPosition` | `LREAL` | `` | Actual position |
| `i_fDeceleration` | `LREAL` | `` | Deceleration [>0] |
| `i_fJerk` | `LREAL` | `` | Jerk [>0] |
| `i_fModuloFactor` | `LREAL` | `` | Modulo factor of the axis |
| `i_fTimeDelay` | `LREAL` | `50` | Extra tolerance to avoid moving backwards by timing difference |




