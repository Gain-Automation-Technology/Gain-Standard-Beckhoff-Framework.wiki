[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sCreateMessage.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sCreateMessage.TcPOU)

# F_sCreateMessage (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_sCreateMessage {
        +i_sMessageType
        +i_sStartCharacters
        +i_sStopCharacters
        +i_sSeperationCharacters
        +iq_asMessageSegments
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_sMessageType` |`STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)`| Input |  |
| `i_sStartCharacters` |`STRING`| Input |  |
| `i_sStopCharacters` |`STRING`| Input |  |
| `i_sSeperationCharacters` |`STRING`| Input |  |
| `iq_asMessageSegments` |`ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)`| InOut |  |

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
	i_sSeperationCharacters	: STRING;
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
| `i_sSeperationCharacters` | `STRING` | `` |  |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_asMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `t_nIndex` | `USINT` | `` |  |
| `t_nMessageLength` | `INT` | `` |  |
