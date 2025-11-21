[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_Simulation (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Simulation/FB_Simulation.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Simulation/FB_Simulation.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bReqSimulationOn` | Input | `BOOL` | | Request simulation, no hardware used/needed |
| `q_bStaOn` | Output | `BOOL` | | Status simulation is on/active |
| `q_bStaOff` | Output | `BOOL` | | Status simulation is off/inactive |
| `q_bStaOsr` | Output | `BOOL` | | Status simulation is on/active in the first cycle |
| `q_bStaOsf` | Output | `BOOL` | | Status simulation is off/inactive in the first cycle (after it was on/active) |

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
