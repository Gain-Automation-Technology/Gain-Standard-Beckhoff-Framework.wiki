
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Simulation/FB_Simulation.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Simulation/FB_Simulation.TcPOU)


# FB_Simulation (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)

This function gives easy to use statusses about simulation, such as simulation on, off, osr and osf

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

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqSimulationOn` | `BOOL` |  | Request simulation, no hardware used/needed |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bStaOn` | `BOOL` |  | Status simulation is on/active |
| `q_bStaOff` | `BOOL` |  | Status simulation is off/inactive |
| `q_bStaOsr` | `BOOL` |  | Status simulation is on/active in the first cycle |
| `q_bStaOsf` | `BOOL` |  | Status simulation is off/inactive in the first cycle (after it was on/active) |






