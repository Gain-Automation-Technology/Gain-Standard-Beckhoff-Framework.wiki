
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcShortestStopPosition.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcShortestStopPosition.TcPOU)


# F_fCalcShortestStopPosition (FUNCTION)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)

This function calculates the shortest position a servo axis can stop with the given deceleration and jerk.<br>The axis must run at constant speed.<br>Return value is the calculated closest stop position.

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
    }
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_fActualSpeed` | `LREAL` |  | Actual speed, must be constant |
| `i_fActualAcceleration` | `LREAL` |  | Actual acceleration |
| `i_fActualPosition` | `LREAL` |  | Actual position |
| `i_fDeceleration` | `LREAL` |  | Deceleration [>0] |
| `i_fJerk` | `LREAL` |  | Jerk [>0] |
| `i_fTolerance` | `LREAL` |  | Extra tolerance to avoid moving backwards |












