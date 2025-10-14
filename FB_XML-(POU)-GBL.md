[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/XML/FB_XML.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/XML/FB_XML.TcPOU)

# FB_XML (FUNCTION_BLOCK)

## Description

The Functionblock FB_XML can be used to read/write data (values of PLC-variables) to/from XML-files.

## Declaration

```st
(* The Functionblock FB_XML can be used to read/write data (values of PLC-variables) to/from XML-files. *)
FUNCTION_BLOCK FB_XML EXTENDS FB_Base
VAR_INPUT
	i_sCfgAmsNetID		: T_AmsNetID := '';			// AmsNetID of XML Server ('' = localhost)
	i_tmCfgTimeOut		: TIME := T#2S;				// Timeout for reading/writing
END_VAR
VAR_OUTPUT
	q_bStaReading		: BOOL;						// Busy reading XML
	q_bStaWriting		: BOOL;						// Busy writing XML
	q_bStaError			: BOOL;						// Error status
	{attribute 'displaymode':='hex'}
	q_nErrorCode		: UDINT;					// TC3 XML error code
END_VAR
VAR

	/// -- Sequencer
	s_fbSeqTimer		: FB_SeqTimer;
	s_eSeqXML			: E_XML_Seq	:= E_XML_Seq.Init;

	/// -- tc2_xmldatasrv
	s_fbRead			: FB_XmlSrvRead;
	s_fbWrite			: FB_XmlSrvWrite;
	s_fbReadByName		: FB_XmlSrvReadByName;
	s_fbWriteByName		: FB_XmlSrvWriteByName;
	
	/// -- Variables
	s_bExeRead			: BOOL;
	s_bExeReadByName	: BOOL;
	s_bExeWrite			: BOOL;
	s_bExeWriteByName	: BOOL;	
	
	/// -- Statistics	
	s_nCounterError 	: LINT;
	s_nCounterRead		: LINT;
	s_nCounterWrite		: LINT;
END_VAR
```

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaReading` | `BOOL` | `` | Busy reading XML |
| `q_bStaWriting` | `BOOL` | `` | Busy writing XML |
| `q_bStaError` | `BOOL` | `` | Error status |
| `q_nErrorCode` | `UDINT` | `` | TC3 XML error code |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sCfgAmsNetID` | `T_AmsNetID` | `''` | AmsNetID of XML Server ('' = localhost) |
| `i_tmCfgTimeOut` | `TIME` | `T#2S` | Timeout for reading/writing |
| `s_fbSeqTimer` | `FB_SeqTimer` | `` | / -- Sequencer |
| `s_eSeqXML` | [E_XML_Seq](E_XML_Seq-%28DUT%29-GBL) | `E_XML_Seq.Init` |  |
| `s_fbRead` | `FB_XmlSrvRead` | `` | / -- tc2_xmldatasrv |
| `s_fbWrite` | `FB_XmlSrvWrite` | `` |  |
| `s_fbReadByName` | `FB_XmlSrvReadByName` | `` |  |
| `s_fbWriteByName` | `FB_XmlSrvWriteByName` | `` |  |
| `s_bExeRead` | `BOOL` | `` | / -- Variables |
| `s_bExeReadByName` | `BOOL` | `` |  |
| `s_bExeWrite` | `BOOL` | `` |  |
| `s_bExeWriteByName` | `BOOL` | `` |  |
| `s_nCounterError` | `LINT` | `` | / -- Statistics |
| `s_nCounterRead` | `LINT` | `` |  |
| `s_nCounterWrite` | `LINT` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_SetErrorCode` | `` |
| `m_Main` | `` |
| `m_Read` | `` |
| `m_ReadByName` | `` |
| `m_ResetError` | `` |
| `m_Write` | `` |
| `m_WriteByName` | `` |
