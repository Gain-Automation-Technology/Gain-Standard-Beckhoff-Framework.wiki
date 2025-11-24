
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/XML/FB_XML.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/XML/FB_XML.TcPOU)


# FB_XML (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

The Functionblock FB_XML can be used to read/write data (values of PLC-variables) to/from XML-files.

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
        +i_sCfgAmsNetID : T_AmsNetID
        +i_tmCfgTimeOut : TIME
    }

    class FB_Base {
    }

    FB_XML --|> FB_Base : extends
```







## Outputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bStaReading` | `BOOL` | Busy reading XML |
| `q_bStaWriting` | `BOOL` | Busy writing XML |
| `q_bStaError` | `BOOL` | Error status |
| `q_nErrorCode` | `UDINT` | TC3 XML error code |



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
