
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_bCalcDistanceAndTimeToChangeSpeed.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_bCalcDistanceAndTimeToChangeSpeed.TcPOU)

# F_bCalcDistanceAndTimeToChangeSpeed (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)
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
        +s_ft0 : LREAL
        +s_ft1 : LREAL
        +s_ft2 : LREAL
        +s_ft3 : LREAL
        +s_ft4 : LREAL
        +s_fv0 : LREAL
        +s_fv1 : LREAL
        +s_fv2 : LREAL
        +s_fv3 : LREAL
        +s_fv4 : LREAL
        +s_fp0 : LREAL
        +s_fp1 : LREAL
        +s_fp2 : LREAL
        +s_fp3 : LREAL
        +s_fp4 : LREAL
        +s_fV : LREAL
        +s_fA : LREAL
        +s_fAStart : LREAL
        +s_fJ : LREAL
        +s_fCheckV : LREAL
        +s_fVJerk : LREAL
        +s_fVTop : LREAL
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_fA1 | Input | LREAL | F_bCalcDistanceAndTimeToChangeSpeed | Start Acceleration |
| i_fAcc | Input | LREAL | F_bCalcDistanceAndTimeToChangeSpeed | Acceleration [>0] |
| i_fDec | Input | LREAL | F_bCalcDistanceAndTimeToChangeSpeed | Deceleration [>0] |
| i_fJerk | Input | LREAL | F_bCalcDistanceAndTimeToChangeSpeed | Jerk [>0] |
| i_fV1 | Input | LREAL | F_bCalcDistanceAndTimeToChangeSpeed | Start speed v1[<0, =0, >0] |
| i_fV2 | Input | LREAL | F_bCalcDistanceAndTimeToChangeSpeed | End speed v2 [<0, =0, >0] mit v1<>v2 |
| q_fDistance | Output | LREAL | F_bCalcDistanceAndTimeToChangeSpeed | Calculated distance |
| q_tTime | Output | LREAL | F_bCalcDistanceAndTimeToChangeSpeed | Calculated time |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_fV1` | `LREAL` | Start speed v1[<0, =0, >0] |
| `i_fA1` | `LREAL` | Start Acceleration |
| `i_fV2` | `LREAL` | End speed v2 [<0, =0, >0] mit v1<>v2 |
| `i_fAcc` | `LREAL` | Acceleration [>0] |
| `i_fDec` | `LREAL` | Deceleration [>0] |
| `i_fJerk` | `LREAL` | Jerk [>0] |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_fDistance` | `LREAL` | Calculated distance |
| `q_tTime` | `LREAL` | Calculated time |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_ft0` | `LREAL` |  |
| `s_ft1` | `LREAL` |  |
| `s_ft2` | `LREAL` | Time jerk control start of move |
| `s_ft3` | `LREAL` | Time constant Acceleration |
| `s_ft4` | `LREAL` | Time jerk control end of move |
| `s_fv0` | `LREAL` |  |
| `s_fv1` | `LREAL` |  |
| `s_fv2` | `LREAL` | Speed difference start jerk control |
| `s_fv3` | `LREAL` | Speed difference constant acceleration |
| `s_fv4` | `LREAL` | Speed difference end jerk control |
| `s_fp0` | `LREAL` |  |
| `s_fp1` | `LREAL` |  |
| `s_fp2` | `LREAL` | Position difference start jerk control |
| `s_fp3` | `LREAL` | Position difference constant acceleration |
| `s_fp4` | `LREAL` | Position difference end jerk control |
| `s_fV` | `LREAL` |  |
| `s_fA` | `LREAL` |  |
| `s_fAStart` | `LREAL` |  |
| `s_fJ` | `LREAL` |  |
| `s_fCheckV` | `LREAL` |  |
| `s_fVJerk` | `LREAL` |  |
| `s_fVTop` | `LREAL` |  |



