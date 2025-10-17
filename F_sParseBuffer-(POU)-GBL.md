[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseBuffer.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseBuffer.TcPOU)

# F_sParseBuffer (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_sParseBuffer {
        +i_sStartCharacters
        +i_sStopCharacters
        +i_sSeperationCharacters
        +i_bEnableCheckMessageLength
        +i_bEnableLogging
        +i_itfResponder
        +iq_sBuffer
        +iq_asMessageSegments
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_sStartCharacters` |`STRING`| Input |  |
| `i_sStopCharacters` |`STRING`| Input |  |
| `i_sSeperationCharacters` |`STRING`| Input |  |
| `i_bEnableCheckMessageLength` |`BOOL`| Input | Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored. |
| `i_bEnableLogging` |`BOOL`| Input | Write some debug information to output window |
| `i_itfResponder` |`ITF_TcpIp_Responder`| Input | An interface variable is always a reference, therefore the prefix 'iq_' is correct. |
| `iq_sBuffer` |`STRING(255)`| InOut |  |
| `iq_asMessageSegments` |`ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)`| InOut |  |

## Description

Function to parse the buffer, returns BOOL

## Declaration

```st
(* Function to parse the buffer, returns BOOL *)
FUNCTION F_sParseBuffer : BOOL
VAR_INPUT
	i_sStartCharacters			: STRING;
	i_sStopCharacters			: STRING;
	i_sSeperationCharacters		: STRING;
	i_bEnableCheckMessageLength	: BOOL := FALSE;		//Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored.
	i_bEnableLogging			: BOOL := FALSE;		//Write some debug information to output window
	i_itfResponder				: ITF_TcpIp_Responder;	//An interface variable is always a reference, therefore the prefix 'iq_' is correct.
END_VAR
VAR_IN_OUT
	iq_sBuffer					: STRING(255);
	iq_asMessageSegments		: ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize);
	
END_VAR
VAR
	t_nStartCharPos	: INT;
	t_nStopCharPos	: INT;
	t_sMessage		: STRING(255);
	t_sBufferStart	: STRING(255);
	
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sStartCharacters` | `STRING` | `` |  |
| `i_sStopCharacters` | `STRING` | `` |  |
| `i_sSeperationCharacters` | `STRING` | `` |  |
| `i_bEnableCheckMessageLength` | `BOOL` | `FALSE` | Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored. |
| `i_bEnableLogging` | `BOOL` | `FALSE` | Write some debug information to output window |
| `i_itfResponder` | `ITF_TcpIp_Responder` | `` | An interface variable is always a reference, therefore the prefix 'iq_' is correct. |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_sBuffer` | `STRING(255)` | `` |  |
| `iq_asMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `t_nStartCharPos` | `INT` | `` |  |
| `t_nStopCharPos` | `INT` | `` |  |
| `t_sMessage` | `STRING(255)` | `` |  |
| `t_sBufferStart` | `STRING(255)` | `` |  |
