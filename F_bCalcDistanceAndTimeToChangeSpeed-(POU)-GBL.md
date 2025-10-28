

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# F_bCalcDistanceAndTimeToChangeSpeed (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Motion Functions/F_bCalcDistanceAndTimeToChangeSpeed.TcPOU](GBL/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_bCalcDistanceAndTimeToChangeSpeed.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)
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
| `i_fV1` | `LREAL` | `` | Start speed v1[&lt;0, =0, &gt;0] |
| `i_fA1` | `LREAL` | `` | Start Acceleration |
| `i_fV2` | `LREAL` | `` | End speed v2 [&lt;0, =0, &gt;0] mit v1&lt;&gt;v2 |
| `i_fAcc` | `LREAL` | `` | Acceleration [&gt;0] |
| `i_fDec` | `LREAL` | `` | Deceleration [&gt;0] |
| `i_fJerk` | `LREAL` | `` | Jerk [&gt;0] |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_fDistance` | `LREAL` | `` | Calculated distance |
| `q_tTime` | `LREAL` | `` | Calculated time |



