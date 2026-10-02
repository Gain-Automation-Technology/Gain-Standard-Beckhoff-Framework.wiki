[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/XML/FB_XML.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/XML/FB_XML.TcPOU)


# FB_XML (FUNCTION_BLOCK)



## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

The Functionblock FB_XML can be used to read/write data (values of PLC-variables) to/from XML-files.

## Class Diagram
```mermaid
classDiagram
    class FB_XML {
        +i_sCfgAmsNetID : T_AmsNetID
        +i_tmCfgTimeOut : TIME
        +q_bStaReading : BOOL
        +q_bStaWriting : BOOL
        +q_bStaError : BOOL
        +q_nErrorCode : UDINT
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
        +m_Read() : BOOL
        +m_ReadByName() : BOOL
        +m_ResetError() : BOOL
        +m_Write() : BOOL
        +m_WriteByName() : BOOL
    }

    class FB_Base {
    }

    FB_XML --|> FB_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_sCfgAmsNetID` | `T_AmsNetID` |  | AmsNetID of XML Server ('' = localhost) |
| `i_tmCfgTimeOut` | `TIME` |  | Timeout for reading/writing |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bStaReading` | `BOOL` |  | Busy reading XML |
| `q_bStaWriting` | `BOOL` |  | Busy writing XML |
| `q_bStaError` | `BOOL` |  | Error status |
| `q_nErrorCode` | `UDINT` |  | TC3 XML error code |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
<details>
<summary><strong>m_Read</strong> → BOOL</summary>

Method to read data from a XML-file and initialise the PLC variable (identified by address and size) with this data. <br>Returns TRUE when XML is successfully read
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_pDestination` | `PVOID` | INPUT | Pointer to destination variable |
| `i_nSizeOfDest` | `UDINT` | INPUT | Size of destination |
| `i_sFileName` | `T_MaxString` | INPUT | Source file name |
| `i_sXPath` | `T_MaxString` | INPUT | Source XML node |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ReadByName</strong> → BOOL</summary>

Method to read data from an XML-file and initialise the PLC variable (identified by symbolic name) with this data. <br>Returns TRUE when XML is successfully read
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sDestination` | `T_MaxString` | INPUT | InstancePath of destination variable |
| `i_sFileName` | `T_MaxString` | INPUT | Source file to be read |
| `i_sXPath` | `T_MaxString` | INPUT | Source XML node(s) to be read |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ResetError</strong> → BOOL</summary>

Method to reset the error status (error is also automaticly resetted on new read/write command). <br>Returns TRUE when an error is resetted
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Write</strong> → BOOL</summary>

Method to write the value of a PLC variable (identified by address and size) to a XML-file. <br>Returns TRUE when XML is successfully written
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_pSource` | `PVOID` | INPUT | Pointer to source variable |
| `i_nSizeOfSource` | `UDINT` | INPUT | Size of source |
| `i_sFileName` | `T_MaxString` | INPUT | Destination file name |
| `i_sXPath` | `T_MaxString` | INPUT | Destination XML node |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_WriteByName</strong> → BOOL</summary>

Method to write the value of a PLC variable (identified by symbolic name) to a XML-file. <br>Returns TRUE when XML is successfully written
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sSource` | `T_MaxString` | INPUT | InstancePath of the source variable |
| `i_sFileName` | `T_MaxString` | INPUT | Destination File to be written |
| `i_sXPath` | `T_MaxString` | INPUT | Destination XML node(s) |
#### Returns
**BOOL**
</details>
