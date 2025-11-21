[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_XML (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/XML/FB_XML.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/XML/FB_XML.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `q_bStaReading` | Output | `BOOL` | | Busy reading XML |
| `q_bStaWriting` | Output | `BOOL` | | Busy writing XML |
| `q_bStaError` | Output | `BOOL` | | Error status |
| `q_nErrorCode` | Output | `UDINT` | | TC3 XML error code |
| `m_Main` | Method | `` | | Main method of the FB |
| `m_Read` | Method | `` | | Method to read data from a XML-file and initialise the PLC variable (identified by address and size) with this data. 
Returns TRUE when XML is successfully read |
| `m_ReadByName` | Method | `` | | Method to read data from an XML-file and initialise the PLC variable (identified by symbolic name) with this data. 
Returns TRUE when XML is successfully read |
| `m_ResetError` | Method | `` | | Method to reset the error status (error is also automaticly resetted on new read/write command). 
Returns TRUE when an error is resetted |
| `m_Write` | Method | `` | | Method to write the value of a PLC variable (identified by address and size) to a XML-file. 
Returns TRUE when XML is successfully written |
| `m_WriteByName` | Method | `` | | Method to write the value of a PLC variable (identified by symbolic name) to a XML-file. 
Returns TRUE when XML is successfully written |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
| `s_fbSeqTimer` | [FB_SeqTimer](FB_SeqTimer-%28POU%29-GSBF_Common) | `` | / -- Sequencer |
| `s_eSeqXML` | [E_XML_Seq](E_XML_Seq-%28DUT%29-GSBF_Common) | `E_XML_Seq.Init` |  |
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
