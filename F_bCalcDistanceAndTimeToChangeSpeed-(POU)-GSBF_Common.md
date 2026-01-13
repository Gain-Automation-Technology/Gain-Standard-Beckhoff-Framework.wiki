
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_bCalcDistanceAndTimeToChangeSpeed.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_bCalcDistanceAndTimeToChangeSpeed.TcPOU)


# F_bCalcDistanceAndTimeToChangeSpeed (FUNCTION)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)

This function calculates the distance and time needed to change speed.<br>Parameters are correct when:<br>- V1 <> V2<br>- V1 AND V2 >= 0<br>- Acceleration, deceleration and jerk > 0<br>Return value:<br>- FALSE => Incorect input parameters<br>- TRUE => Correct input parametes

## Class Diagram
```mermaid
classDiagram
    class F_bCalcDistanceAndTimeToChangeSpeed {
        +i_fV1 : LREAL
        +i_fA1 : LREAL
        +i_fV2 : LREAL
        +i_fAcc : LREAL
        +i_fDec : LREAL
        +i_fJerk : LREAL
        +q_fDistance : LREAL
        +q_tTime : LREAL
    }
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_fV1` | `LREAL` |  | Start speed v1[<0, =0, >0] |
| `i_fA1` | `LREAL` |  | Start Acceleration |
| `i_fV2` | `LREAL` |  | End speed v2 [<0, =0, >0] mit v1<>v2 |
| `i_fAcc` | `LREAL` |  | Acceleration [>0] |
| `i_fDec` | `LREAL` |  | Deceleration [>0] |
| `i_fJerk` | `LREAL` |  | Jerk [>0] |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_fDistance` | `LREAL` |  | Calculated distance |
| `q_tTime` | `LREAL` |  | Calculated time |








