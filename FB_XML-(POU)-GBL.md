

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_XML (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/XML/FB_XML.TcPOU](GBL/POUs/5_Auxiliary/XML/FB_XML.TcPOU)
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
    }

    class FB_Base {
    }

    FB_XML --|> FB_Base : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_XML | m_Main | Method | Main method of the FB |
| FB_XML | m_Read | Method | Method to read data from a XML-file and initialise the PLC variable (identified by address and size) with this data.  Returns TRUE when XML is successfully read |
| FB_XML | m_ReadByName | Method | Method to read data from an XML-file and initialise the PLC variable (identified by symbolic name) with this data.  Returns TRUE when XML is successfully read |
| FB_XML | m_ResetError | Method | Method to reset the error status (error is also automaticly resetted on new read/write command).  Returns TRUE when an error is resetted |
| FB_XML | m_Write | Method | Method to write the value of a PLC variable (identified by address and size) to a XML-file.  Returns TRUE when XML is successfully written |
| FB_XML | m_WriteByName | Method | Method to write the value of a PLC variable (identified by symbolic name) to a XML-file.  Returns TRUE when XML is successfully written |
| FB_Base | p_sInstancePath | Property |  |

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
