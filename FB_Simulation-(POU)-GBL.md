

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_Simulation (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Simulation/FB_Simulation.TcPOU](GBL/POUs/5_Auxiliary/Simulation/FB_Simulation.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)
## Class Diagram

```mermaid
classDiagram
    class FB_Simulation {
        +i_bReqSimulationOn : BOOL
        +q_bStaOn : BOOL
        +q_bStaOff : BOOL
        +q_bStaOsr : BOOL
        +q_bStaOsf : BOOL
    }

    class fb_base {
    }

    FB_Simulation --|> fb_base : extends
```



## Relationships

### Inheritance/Extension

- Extends: `fb_base`
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqSimulationOn` | `BOOL` | `FALSE` | Request simulation, no hardware used/needed |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaOn` | `BOOL` | `` | Status simulation is on/active |
| `q_bStaOff` | `BOOL` | `` | Status simulation is off/inactive |
| `q_bStaOsr` | `BOOL` | `` | Status simulation is on/active in the first cycle |
| `q_bStaOsf` | `BOOL` | `` | Status simulation is off/inactive in the first cycle (after it was on/active) |



