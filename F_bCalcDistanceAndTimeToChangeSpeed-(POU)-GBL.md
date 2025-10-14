# F_bCalcDistanceAndTimeToChangeSpeed (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Motion Functions/F_bCalcDistanceAndTimeToChangeSpeed.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc Motion Functions/F_bCalcDistanceAndTimeToChangeSpeed.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)

## Class Diagram

```mermaid
classDiagram
    class F_bCalcDistanceAndTimeToChangeSpeed {
        +i_fV1: LREAL
        +i_fA1: LREAL
        +i_fV2: LREAL
        +i_fAcc: LREAL
        +i_fDec: LREAL
        +i_fJerk: LREAL
        +q_fDistance: LREAL
        +q_tTime: LREAL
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

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_ft0` |`LREAL`| `` |  |
| `s_ft1` |`LREAL`| `` |  |
| `s_ft2` |`LREAL`| `` | Time jerk control start of move |
| `s_ft3` |`LREAL`| `` | Time constant Acceleration |
| `s_ft4` |`LREAL`| `` | Time jerk control end of move |
| `s_fv0` |`LREAL`| `` |  |
| `s_fv1` |`LREAL`| `` |  |
| `s_fv2` |`LREAL`| `` | Speed difference start jerk control |
| `s_fv3` |`LREAL`| `` | Speed difference constant acceleration |
| `s_fv4` |`LREAL`| `` | Speed difference end jerk control |
| `s_fp0` |`LREAL`| `` |  |
| `s_fp1` |`LREAL`| `` |  |
| `s_fp2` |`LREAL`| `` | Position difference start jerk control |
| `s_fp3` |`LREAL`| `` | Position difference constant acceleration |
| `s_fp4` |`LREAL`| `` | Position difference end jerk control |
| `s_fV` |`LREAL`| `` |  |
| `s_fA` |`LREAL`| `` |  |
| `s_fAStart` |`LREAL`| `` |  |
| `s_fJ` |`LREAL`| `` |  |
| `s_fCheckV` |`LREAL`| `` |  |
| `s_fVJerk` |`LREAL`| `` |  |
| `s_fVTop` |`LREAL`| `` |  |


