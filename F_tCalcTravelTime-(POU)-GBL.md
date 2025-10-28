

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# F_tCalcTravelTime (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Motion Functions/F_tCalcTravelTime.TcPOU](GBL/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_tCalcTravelTime.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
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

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fVelocity` | `LREAL` | `` | Mandatory value |
| `i_fDistance` | `LREAL` | `` | Mandatory value |
| `i_fAcceleration` | `LREAL` | `` | If not avaliable set to zero |
| `i_fJerk` | `LREAL` | `` | if not avaliable set to zero |




