# F_fCalcShortestStopPosition (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Motion Functions/F_fCalcShortestStopPosition.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc Motion Functions/F_fCalcShortestStopPosition.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)

## Class Diagram

```mermaid
classDiagram
    class F_fCalcShortestStopPosition {
        +i_fActualSpeed: LREAL
        +i_fActualAcceleration: LREAL
        +i_fActualPosition: LREAL
        +i_fDeceleration: LREAL
        +i_fJerk: LREAL
        +i_fTolerance: LREAL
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
| `i_fTolerance` |`LREAL`| `` | Extra tolerance to avoid moving backwards |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fCalculatedStopDistance` |`LREAL`| `` |  |
| `s_fCalculatedStopTime` |`LREAL`| `` |  |


