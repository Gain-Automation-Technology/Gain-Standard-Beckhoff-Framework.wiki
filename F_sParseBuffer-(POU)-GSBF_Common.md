[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# F_sParseBuffer (FUNCTION)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseBuffer.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseBuffer.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_sStartCharacters` | Input | `STRING` | |  |
| `i_sStopCharacters` | Input | `STRING` | |  |
| `i_sSeparationCharacters` | Input | `STRING` | |  |
| `i_bEnableCheckMessageLength` | Input | `BOOL` | | Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored. |
| `i_bEnableLogging` | Input | `BOOL` | | Write some debug information to output window |
| `i_itfResponder` | Input | `ITF_TcpIp_Responder` | | An interface variable is always a reference, therefore the prefix 'iq_' is correct. |
| `iq_sBuffer` | InOut | `STRING(255)` | |  |
| `iq_asMessageSegments` | InOut | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | |  |

## Description

Function to parse the buffer, returns BOOL

## Declaration

```st
(* Function to parse the buffer, returns BOOL *)
FUNCTION F_sParseBuffer : BOOL
VAR_INPUT
	i_sStartCharacters			: STRING;
	i_sStopCharacters			: STRING;
	i_sSeparationCharacters		: STRING;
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
| `i_sSeparationCharacters` | `STRING` | `` |  |
| `i_bEnableCheckMessageLength` | `BOOL` | `FALSE` | Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored. |
| `i_bEnableLogging` | `BOOL` | `FALSE` | Write some debug information to output window |
| `i_itfResponder` | [ITF_TcpIp_Responder](ITF_TcpIp_Responder-%28ITF%29-GSBF_Common) | `` | An interface variable is always a reference, therefore the prefix 'iq_' is correct. |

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
