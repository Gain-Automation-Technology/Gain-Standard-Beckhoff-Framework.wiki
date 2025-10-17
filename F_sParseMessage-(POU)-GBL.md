[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseMessage.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseMessage.TcPOU)

# F_sParseMessage (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_sParseMessage {
        +i_sMessage
        +i_sSeparationCharacters
        +i_bEnableCheckMessageLength
        +i_bEnableLogging
        +i_itfResponder
        +iq_asMessageSegments
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_sMessage` |`STRING(255)`| Input |  |
| `i_sSeparationCharacters` |`STRING`| Input |  |
| `i_bEnableCheckMessageLength` |`BOOL`| Input | Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored. |
| `i_bEnableLogging` |`BOOL`| Input | Write some debug information to output window. |
| `i_itfResponder` |`ITF_TcpIp_Responder`| Input | An interface variable is always a reference, therefore the prefix 'iq_' is correct. |
| `iq_asMessageSegments` |`ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)`| InOut |  |

## Description

Function to parse the message, returns BOOL

## Declaration

```st
(* Function to parse the message, returns BOOL *)
FUNCTION F_sParseMessage 		: BOOL
VAR_INPUT
	i_sMessage					: STRING(255);
	i_sSeparationCharacters		: STRING;
	i_bEnableCheckMessageLength	: BOOL := FALSE;		//Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored.
	i_bEnableLogging			: BOOL := FALSE;		//Write some debug information to output window.
	i_itfResponder				: ITF_TcpIp_Responder;	//An interface variable is always a reference, therefore the prefix 'iq_' is correct.
END_VAR
VAR_IN_OUT
	iq_asMessageSegments		: ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize);
END_VAR
VAR
	t_bMaxSegmentSizeExceeded	: BOOL;	
	t_sTooLargeMessageSegment	: STRING(255);

	t_nMessageLength		: INT;
	t_sUnparsedMessagePart	: STRING(255);
	
	t_nSeparationCharPos	: INT;
	t_nIndex				: USINT;
	
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sMessage` | `STRING(255)` | `` |  |
| `i_sSeparationCharacters` | `STRING` | `` |  |
| `i_bEnableCheckMessageLength` | `BOOL` | `FALSE` | Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored. |
| `i_bEnableLogging` | `BOOL` | `FALSE` | Write some debug information to output window. |
| `i_itfResponder` | `ITF_TcpIp_Responder` | `` | An interface variable is always a reference, therefore the prefix 'iq_' is correct. |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_asMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `t_bMaxSegmentSizeExceeded` | `BOOL` | `` |  |
| `t_sTooLargeMessageSegment` | `STRING(255)` | `` |  |
| `t_nMessageLength` | `INT` | `` |  |
| `t_sUnparsedMessagePart` | `STRING(255)` | `` |  |
| `t_nSeparationCharPos` | `INT` | `` |  |
| `t_nIndex` | `USINT` | `` |  |
