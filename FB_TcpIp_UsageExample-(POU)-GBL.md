[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/FB_TcpIp_UsageExample.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/TcpIp/FB_TcpIp_UsageExample.TcPOU)

# FB_TcpIp_UsageExample (FUNCTION_BLOCK)

## Description

This FunctionBlock is used as an usage example for the FunctionBlock FB_TcpIp.
In this example an connection with a remote server is made and data can be received and/or sent.

## Declaration

```st
(* This FunctionBlock is used as an usage example for the FunctionBlock FB_TcpIp.
In this example an connection with a remote server is made and data can be received and/or sent. *)
FUNCTION_BLOCK PUBLIC FB_TcpIp_UsageExample EXTENDS FB_Base IMPLEMENTS ITF_TcpIp_Responder
VAR CONSTANT
	c_sStartCharacters			: STRING := '&';
	c_sStopCharacters			: STRING := '*';
	c_sSeperationCharacters		: STRING := ';';
END_VAR
VAR
	//TcpIp
	s_fbTcpIp						: FB_TcpIp;
	
	//Required memory for storing message info
	s_sBuffer						: STRING(255);
	s_asReceivedMessageSegments	: ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize);
	s_asToSendMessageSegments		: ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize);
	
	//Control bits
	s_bReqTcpIpEnable	: BOOL;
	
	s_bReqSend			: BOOL;
	s_bRequireSendAck	: BOOL;
	
	s_bReqQuerySendAck	: BOOL;
	
	s_bReqSendReset		: BOOL;
		
	//For testing and demonstration
	s_sReceivedMessage					: STRING(255);
	s_sMessageToSend					: STRING(255);
	
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `c_sStartCharacters` | `STRING` | `'&'` |  |
| `c_sStopCharacters` | `STRING` | `'*'` |  |
| `c_sSeperationCharacters` | `STRING` | `'` |  |
| `s_fbTcpIp` | `FB_TcpIp` | `` | TcpIp |
| `s_sBuffer` | `STRING(255)` | `` | Required memory for storing message info |
| `s_asReceivedMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | `` |  |
| `s_asToSendMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | `` |  |
| `s_bReqTcpIpEnable` | `BOOL` | `` | Control bits |
| `s_bReqSend` | `BOOL` | `` |  |
| `s_bRequireSendAck` | `BOOL` | `` |  |
| `s_bReqQuerySendAck` | `BOOL` | `` |  |
| `s_bReqSendReset` | `BOOL` | `` |  |
| `s_sReceivedMessage` | `STRING(255)` | `` | For testing and demonstration |
| `s_sMessageToSend` | `STRING(255)` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_TcpIp_Responder` | `` |
