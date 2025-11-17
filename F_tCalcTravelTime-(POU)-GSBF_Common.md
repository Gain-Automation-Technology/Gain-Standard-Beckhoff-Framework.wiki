
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_tCalcTravelTime.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_tCalcTravelTime.TcPOU)

# F_tCalcTravelTime (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class F_tCalcTravelTime {
        +i_fVelocity : LREAL
        +i_fDistance : LREAL
        +i_fAcceleration : LREAL
        +i_fJerk : LREAL
        +s_stValue1 : ST_ComplexValue
        +s_stValue2 : ST_ComplexValue
        +s_stValue3 : ST_ComplexValue
        +s_fa : LREAL
        +s_fb : LREAL
        +s_fc : LREAL
        +s_fd : LREAL
        +s_fTime : LREAL
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_fAcceleration | Input | LREAL | F_tCalcTravelTime | If not avaliable set to zero |
| i_fDistance | Input | LREAL | F_tCalcTravelTime | Mandatory value |
| i_fJerk | Input | LREAL | F_tCalcTravelTime | if not avaliable set to zero |
| i_fVelocity | Input | LREAL | F_tCalcTravelTime | Mandatory value |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_fVelocity` | `LREAL` | Mandatory value |
| `i_fDistance` | `LREAL` | Mandatory value |
| `i_fAcceleration` | `LREAL` | If not avaliable set to zero |
| `i_fJerk` | `LREAL` | if not avaliable set to zero |



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_stValue1` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GSBF_Common) |  |
| `s_stValue2` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GSBF_Common) |  |
| `s_stValue3` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GSBF_Common) |  |
| `s_fa` | `LREAL` |  |
| `s_fb` | `LREAL` |  |
| `s_fc` | `LREAL` |  |
| `s_fd` | `LREAL` |  |
| `s_fTime` | `LREAL` |  |



