
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/XML/FB_XML.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/XML/FB_XML.TcPOU)

# FB_XML (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Outputs](#outputs)- [Methods](#methods)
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
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaReading` | `BOOL` | `` | Busy reading XML |
| `q_bStaWriting` | `BOOL` | `` | Busy writing XML |
| `q_bStaError` | `BOOL` | `` | Error status |
| `q_nErrorCode` | `UDINT` | `` | TC3 XML error code |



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
