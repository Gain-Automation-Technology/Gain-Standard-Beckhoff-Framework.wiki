
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_tCalcTravelTime.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_tCalcTravelTime.TcPOU)


# F_tCalcTravelTime (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

Calculate the travel time for a certain distance.
solve t for a certain distance s .
Solve formula s = v.t + 1/2at^2 + 1/6jt^3.
Return value is the calculated travel time.

## Class Diagram
```mermaid
classDiagram
    class F_tCalcTravelTime {
        +i_fVelocity : LREAL
        +i_fDistance : LREAL
        +i_fAcceleration : LREAL
        +i_fJerk : LREAL
    }
```





## Inputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_fVelocity` | `LREAL` | Mandatory value |
| `i_fDistance` | `LREAL` | Mandatory value |
| `i_fAcceleration` | `LREAL` | If not avaliable set to zero |
| `i_fJerk` | `LREAL` | if not avaliable set to zero |






