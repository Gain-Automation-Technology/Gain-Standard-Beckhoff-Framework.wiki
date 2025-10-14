[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU)

# FB_DigitalOutput (FUNCTION_BLOCK)

## Description

This functionblock writes the digital output to the hardware
The Function can invert the digital output according to the configuration (ST_DigitalOutput_Config). 
It also gives the possibility to locally force the digital output.

## Declaration

```st
(* This functionblock writes the digital output to the hardware

The Function can invert the digital output according to the configuration (ST_DigitalOutput_Config). 
It also gives the possibility to locally force the digital output. *)
FUNCTION_BLOCK FB_DigitalOutput EXTENDS FB_Base IMPLEMENTS ITF_IO_DigitalOutput
VAR_INPUT
	i_stConfig				: ST_DigitalOutput_Config;			(* Config Interface *)
	i_bReqOutput			: BOOL;		// requested value for output (can be inverted) 
END_VAR
VAR_OUTPUT
	q_bStaOutput			: BOOL;
END_VAR
VAR
	Q_bOut AT %Q*			: BOOL;		//  IO var 
	s_bReqOutput			: BOOL;		// requested value for output (can be inverted)
	
// Forcing
	s_bStaForce_On			: BOOL;
	s_bActForce_Value		: BOOL;

// Simulation
	s_bStaSimulation_On		: BOOL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` | [ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL) | `` | Config Interface |
| `i_bReqOutput` | `BOOL` | `` | requested value for output (can be inverted) |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaOutput` | `BOOL` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bReqOutput` | `BOOL` | `` | requested value for output (can be inverted) |
| `s_bStaForce_On` | `BOOL` | `` | Forcing |
| `s_bActForce_Value` | `BOOL` | `` |  |
| `s_bStaSimulation_On` | `BOOL` | `` | Simulation |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_ForceOff` | `` |
| `m_ForceOn` | `` |
| `m_Main` | `` |
| `m_SimulationOff` | `` |
| `m_SimulationOn` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaValue` | `` |
| `p_rstConfig` | `` |
