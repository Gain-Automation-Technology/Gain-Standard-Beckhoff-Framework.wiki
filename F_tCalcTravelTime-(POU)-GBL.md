# F_tCalcTravelTime (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Motion Functions/F_tCalcTravelTime.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc Motion Functions/F_tCalcTravelTime.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)

## Class Diagram

```mermaid
classDiagram
    class F_tCalcTravelTime {
        +i_fVelocity: LREAL
        +i_fDistance: LREAL
        +i_fAcceleration: LREAL
        +i_fJerk: LREAL
    }
```


## Related Components

This POU uses the following components:- `ST_ComplexValue`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fVelocity` |`LREAL`| `` | Mandatory value |
| `i_fDistance` |`LREAL`| `` | Mandatory value |
| `i_fAcceleration` |`LREAL`| `` | If not avaliable set to zero |
| `i_fJerk` |`LREAL`| `` | if not avaliable set to zero |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_stValue1` |[ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL)| `` |  |
| `s_stValue2` |[ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL)| `` |  |
| `s_stValue3` |[ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL)| `` |  |
| `s_fa` |`LREAL`| `` |  |
| `s_fb` |`LREAL`| `` |  |
| `s_fc` |`LREAL`| `` |  |
| `s_fd` |`LREAL`| `` |  |
| `s_fTime` |`LREAL`| `` |  |


