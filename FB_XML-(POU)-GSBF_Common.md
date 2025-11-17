
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/XML/FB_XML.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/XML/FB_XML.TcPOU)

# FB_XML (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_XML {
        +m_Main()
        +m_Read()
        +m_ReadByName()
        +m_ResetError()
        +m_Write()
        +m_WriteByName()
        +p_sInstancePath : FB_Base
        +q_bStaReading : BOOL
        +q_bStaWriting : BOOL
        +q_bStaError : BOOL
        +q_nErrorCode : UDINT
        +s_fbSeqTimer : FB_SeqTimer
        +s_eSeqXML : E_XML_Seq
        +s_fbRead : FB_XmlSrvRead
        +s_fbWrite : FB_XmlSrvWrite
        +s_fbReadByName : FB_XmlSrvReadByName
        +s_fbWriteByName : FB_XmlSrvWriteByName
        +s_bExeRead : BOOL
        +s_bExeReadByName : BOOL
        +s_bExeWrite : BOOL
        +s_bExeWriteByName : BOOL
        +s_nCounterError : LINT
        +s_nCounterRead : LINT
        +s_nCounterWrite : LINT
    }

    class FB_Base {
    }

    FB_XML --|> FB_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | FB_XML | Main method of the FB |
| m_Read | Method |  | FB_XML | Method to read data from a XML-file and initialise the PLC variable (identified by address and size) with this data.  Returns TRUE when XML is successfully read |
| m_ReadByName | Method |  | FB_XML | Method to read data from an XML-file and initialise the PLC variable (identified by symbolic name) with this data.  Returns TRUE when XML is successfully read |
| m_ResetError | Method |  | FB_XML | Method to reset the error status (error is also automaticly resetted on new read/write command).  Returns TRUE when an error is resetted |
| m_Write | Method |  | FB_XML | Method to write the value of a PLC variable (identified by address and size) to a XML-file.  Returns TRUE when XML is successfully written |
| m_WriteByName | Method |  | FB_XML | Method to write the value of a PLC variable (identified by symbolic name) to a XML-file.  Returns TRUE when XML is successfully written |
| q_bStaError | Output | BOOL | FB_XML | Error status |
| q_bStaReading | Output | BOOL | FB_XML | Busy reading XML |
| q_bStaWriting | Output | BOOL | FB_XML | Busy writing XML |
| q_nErrorCode | Output | UDINT | FB_XML | TC3 XML error code |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bStaReading` | `BOOL` | Busy reading XML |
| `q_bStaWriting` | `BOOL` | Busy writing XML |
| `q_bStaError` | `BOOL` | Error status |
| `q_nErrorCode` | `UDINT` | TC3 XML error code |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_sCfgAmsNetID` | `T_AmsNetID` | AmsNetID of XML Server ('' = localhost) |
| `i_tmCfgTimeOut` | `TIME` | Timeout for reading/writing |
| `s_fbSeqTimer` | [FB_SeqTimer](FB_SeqTimer-%28POU%29-GSBF_Common) | / -- Sequencer |
| `s_eSeqXML` | [E_XML_Seq](E_XML_Seq-%28DUT%29-GSBF_Common) |  |
| `s_fbRead` | `FB_XmlSrvRead` | / -- tc2_xmldatasrv |
| `s_fbWrite` | `FB_XmlSrvWrite` |  |
| `s_fbReadByName` | `FB_XmlSrvReadByName` |  |
| `s_fbWriteByName` | `FB_XmlSrvWriteByName` |  |
| `s_bExeRead` | `BOOL` | / -- Variables |
| `s_bExeReadByName` | `BOOL` |  |
| `s_bExeWrite` | `BOOL` |  |
| `s_bExeWriteByName` | `BOOL` |  |
| `s_nCounterError` | `LINT` | / -- Statistics |
| `s_nCounterRead` | `LINT` |  |
| `s_nCounterWrite` | `LINT` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
<details>
<summary><strong>m_Read</strong></summary>

Method to read data from a XML-file and initialise the PLC variable (identified by address and size) with this data. 
Returns TRUE when XML is successfully read
</details>
<details>
<summary><strong>m_ReadByName</strong></summary>

Method to read data from an XML-file and initialise the PLC variable (identified by symbolic name) with this data. 
Returns TRUE when XML is successfully read
</details>
<details>
<summary><strong>m_ResetError</strong></summary>

Method to reset the error status (error is also automaticly resetted on new read/write command). 
Returns TRUE when an error is resetted
</details>
<details>
<summary><strong>m_Write</strong></summary>

Method to write the value of a PLC variable (identified by address and size) to a XML-file. 
Returns TRUE when XML is successfully written
</details>
<details>
<summary><strong>m_WriteByName</strong></summary>

Method to write the value of a PLC variable (identified by symbolic name) to a XML-file. 
Returns TRUE when XML is successfully written
</details>
