# F_fCalcShortestModuloStopPosition (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Motion Functions/F_fCalcShortestModuloStopPosition.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc Motion Functions/F_fCalcShortestModuloStopPosition.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)

## Class Diagram

```mermaid
classDiagram
    class F_fCalcShortestModuloStopPosition {
        +i_fActualSpeed: LREAL
        +i_fActualAcceleration: LREAL
        +i_fActualPosition: LREAL
        +i_fDeceleration: LREAL
        +i_fJerk: LREAL
        +i_fModuloFactor: LREAL
        +i_fTimeDelay: LREAL = 50
    }
```



## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fActualSpeed` |`LREAL`| `` | Actual speed, must be constant |
| `i_fActualAcceleration` |`LREAL`| `` |  |
| `i_fActualPosition` |`LREAL`| `` | Actual position |
| `i_fDeceleration` |`LREAL`| `` | Deceleration [&gt;0] |
| `i_fJerk` |`LREAL`| `` | Jerk [&gt;0] |
| `i_fModuloFactor` |`LREAL`| `` | Modulo factor of the axis |
| `i_fTimeDelay` |`LREAL`| `50` | Extra tolerance to avoid moving backwards by timing difference |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fCalculatedTolerance` |`LREAL`| `` | Calculated tolerance for timing difference (50ms compensation for 5ms task = 1/3 gap) |
| `s_fCalculatedStopPosition` |`LREAL`| `` |  |


