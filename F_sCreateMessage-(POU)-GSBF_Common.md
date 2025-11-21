[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# F_sCreateMessage (FUNCTION)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sCreateMessage.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sCreateMessage.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_sMessageType` | Input | `STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | |  |
| `i_sStartCharacters` | Input | `STRING` | |  |
| `i_sStopCharacters` | Input | `STRING` | |  |
| `i_sSeparationCharacters` | Input | `STRING` | |  |
| `iq_asMessageSegments` | InOut | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | |  |

## Description

Function to create message, returns string

## Declaration

```st
(* Function to create message, returns string *)
FUNCTION F_sCreateMessage : STRING(255)
VAR_INPUT
	i_sMessageType			: STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize);
	i_sStartCharacters		: STRING;
	i_sStopCharacters		: STRING;
	i_sSeparationCharacters	: STRING;
END_VAR
VAR_IN_OUT
	iq_asMessageSegments	: ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize);
END_VAR
VAR
	t_nIndex			: USINT;
	t_nMessageLength	: INT;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sMessageType` | `STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | `` |  |
| `i_sStartCharacters` | `STRING` | `` |  |
| `i_sStopCharacters` | `STRING` | `` |  |
| `i_sSeparationCharacters` | `STRING` | `` |  |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_asMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `t_nIndex` | `USINT` | `` |  |
| `t_nMessageLength` | `INT` | `` |  |
