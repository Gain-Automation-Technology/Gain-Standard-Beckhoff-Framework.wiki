[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/4_Control_Modules/CM_XTS_Mover/CM_XTS_Mover.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/4_Control_Modules/CM_XTS_Mover/CM_XTS_Mover.TcPOU)

# CM_XTS_Mover (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK CM_XTS_Mover EXTENDS  CM_Servo_CaAddon IMPLEMENTS ITF_CM_XTS_Mover,ITF_CM_XTS_MoverStation
VAR_INPUT
	i_nMoverNr : INT;
	
	i_itfTransportManager : ITF_XTS_Manager;

END_VAR
VAR_OUTPUT
END_VAR
VAR
	s_nDestination 		: INT;
	s_nActiveStation 	: INT;
	s_bStaAtStation 	: BOOL;
	s_eStationStatus 	: E_CM_XTS_Mover_Status;
	s_bStaHasJob		: BOOL;
	s_bStaTrackReady	: BOOL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_nMoverNr` | `INT` | `` |  |
| `i_itfTransportManager` | `ITF_XTS_Manager` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nDestination` | `INT` | `` |  |
| `s_nActiveStation` | `INT` | `` |  |
| `s_bStaAtStation` | `BOOL` | `` |  |
| `s_eStationStatus` | [E_CM_XTS_Mover_Status](E_CM_XTS_Mover_Status-%28DUT%29-GBL_XTS) | `` |  |
| `s_bStaHasJob` | `BOOL` | `` |  |
| `s_bStaTrackReady` | `BOOL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Init` | `` |
| `m_ClearStationFromMover` | `BOOL` |
| `m_SetArrivedAtStation` | `BOOL` |
| `m_SetBusyAtStation` | `BOOL` |
| `m_SetDoneAtStation` | `BOOL` |
| `m_SetNewDestination` | `BOOL` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaAtStation` | `= 'call'}` |
| `p_bStaHasJob` | `= 'call'}` |
| `p_bStaTrackReady` | `= 'call'}` |
| `p_eStatus` | `= 'call'}` |
| `p_itfMoverStation` | `ITF_CM_XTS_MoverStation` |
| `p_itfServo` | `ITF_CM_ServoBase` |
| `p_itfServo_CA_Addon` | `ITF_CM_Servo_CA_Addon` |
| `p_nActiveStation` | `= 'call'}` |
| `p_nMoverNr` | `= 'call'}` |
| `p_nNextDestination` | `= 'call'}` |
