
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_Simulation (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Simulation/FB_Simulation.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Simulation/FB_Simulation.TcPOU)


## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [Outputs](#outputs)

## Class Diagram

```mermaid
classDiagram
    class FB_Simulation {
    }

    class fb_base {
    }

    FB_Simulation --|> fb_base : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|

## Relationships

### Inheritance/Extension

- Extends: `fb_base`
### Interfaces/Implements

- Implements: —


## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqSimulationOn` |`BOOL`| `FALSE` | Request simulation, no hardware used/needed |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaOn` |`BOOL`| `` | Status simulation is on/active |
| `q_bStaOff` |`BOOL`| `` | Status simulation is off/inactive |
| `q_bStaOsr` |`BOOL`| `` | Status simulation is on/active in the first cycle |
| `q_bStaOsf` |`BOOL`| `` | Status simulation is off/inactive in the first cycle (after it was on/active) |


