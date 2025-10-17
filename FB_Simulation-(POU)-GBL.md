[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Simulation/FB_Simulation.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Simulation/FB_Simulation.TcPOU)

# FB_Simulation (FUNCTION_BLOCK)

## Class Diagram

```mermaid
classDiagram
    class FB_Simulation {
        +i_bReqSimulationOn
        +q_bStaOn
        +q_bStaOff
        +q_bStaOsr
        +q_bStaOsf
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_bReqSimulationOn` |`BOOL`| Input | Request simulation, no hardware used/needed |
| `q_bStaOn` |`BOOL`| Output | Status simulation is on/active |
| `q_bStaOff` |`BOOL`| Output | Status simulation is off/inactive |
| `q_bStaOsr` |`BOOL`| Output | Status simulation is on/active in the first cycle |
| `q_bStaOsf` |`BOOL`| Output | Status simulation is off/inactive in the first cycle (after it was on/active) |

## Description

This function gives easy to use statusses about simulation, such as simulation on, off, osr and osf

## Declaration

```st
(* This function gives easy to use statusses about simulation, such as simulation on, off, osr and osf *)
FUNCTION_BLOCK FB_Simulation EXTENDS fb_base
VAR_INPUT
	i_bReqSimulationOn				: BOOL := FALSE;		// Request simulation, no hardware used/needed
END_VAR
VAR_OUTPUT
	q_bStaOn		: BOOL;	// Status simulation is on/active
	q_bStaOff		: BOOL;	// Status simulation is off/inactive
	q_bStaOsr		: BOOL;	// Status simulation is on/active in the first cycle
	q_bStaOsf		: BOOL;	// Status simulation is off/inactive in the first cycle (after it was on/active)
END_VAR
VAR
END_VAR
```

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
