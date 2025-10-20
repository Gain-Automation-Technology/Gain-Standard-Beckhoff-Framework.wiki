
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# F_bCalcDistanceAndTimeToChangeSpeed (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Motion Functions/F_bCalcDistanceAndTimeToChangeSpeed.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_bCalcDistanceAndTimeToChangeSpeed.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [Outputs](#outputs)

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

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fV1` |`LREAL`| `` | Start speed v1[&lt;0, =0, &gt;0] |
| `i_fA1` |`LREAL`| `` | Start Acceleration |
| `i_fV2` |`LREAL`| `` | End speed v2 [&lt;0, =0, &gt;0] mit v1&lt;&gt;v2 |
| `i_fAcc` |`LREAL`| `` | Acceleration [&gt;0] |
| `i_fDec` |`LREAL`| `` | Deceleration [&gt;0] |
| `i_fJerk` |`LREAL`| `` | Jerk [&gt;0] |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_fDistance` |`LREAL`| `` | Calculated distance |
| `q_tTime` |`LREAL`| `` | Calculated time |


