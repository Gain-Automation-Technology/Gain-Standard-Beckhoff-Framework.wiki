
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Simulation/FB_Simulation.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Simulation/FB_Simulation.TcPOU)

# FB_Simulation (FUNCTION_BLOCK)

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


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bReqSimulationOn | Input | BOOL | FB_Simulation | Request simulation, no hardware used/needed |
| q_bStaOff | Output | BOOL | FB_Simulation | Status simulation is off/inactive |
| q_bStaOn | Output | BOOL | FB_Simulation | Status simulation is on/active |
| q_bStaOsf | Output | BOOL | FB_Simulation | Status simulation is off/inactive in the first cycle (after it was on/active) |
| q_bStaOsr | Output | BOOL | FB_Simulation | Status simulation is on/active in the first cycle |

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



