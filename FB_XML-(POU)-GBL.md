# FB_XML (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/XML/FB_XML.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/XML/FB_XML.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_XML {
        +q_bStaReading: BOOL
        +q_bStaWriting: BOOL
        +q_bStaError: BOOL
        +q_nErrorCode: UDINT
        -i_sCfgAmsNetID: T_AmsNetID
        -i_tmCfgTimeOut: TIME
        +m_Main()
        +m_Read()
        +m_ReadByName()
        +m_ResetError()
        +m_Write()
        +m_WriteByName()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_XML --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —


## 🔗 Related Components

This component uses the following components:

- `FB_SeqTimer`
- `FB_XmlSrvRead`
- `FB_XmlSrvReadByName`
- `FB_XmlSrvWrite`
- `FB_XmlSrvWriteByName`

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaReading` |`BOOL`| `` | Busy reading XML |
| `q_bStaWriting` |`BOOL`| `` | Busy writing XML |
| `q_bStaError` |`BOOL`| `` | Error status |
| `q_nErrorCode` |`UDINT`| `` | TC3 XML error code |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sCfgAmsNetID` |`T_AmsNetID`| `&#39;&#39;` | AmsNetID of XML Server (&#39;&#39; = localhost) |
| `i_tmCfgTimeOut` |`TIME`| `T#2S` | Timeout for reading/writing |
| `s_fbSeqTimer` |`FB_SeqTimer`| `` | / -- Sequencer |
| `s_eSeqXML` |[E_XML_Seq](E_XML_Seq-%28DUT%29-GBL)| `E_XML_Seq.Init` |  |
| `s_fbRead` |`FB_XmlSrvRead`| `` | / -- tc2_xmldatasrv |
| `s_fbWrite` |`FB_XmlSrvWrite`| `` |  |
| `s_fbReadByName` |`FB_XmlSrvReadByName`| `` |  |
| `s_fbWriteByName` |`FB_XmlSrvWriteByName`| `` |  |
| `s_bExeRead` |`BOOL`| `` | / -- Variables |
| `s_bExeReadByName` |`BOOL`| `` |  |
| `s_bExeWrite` |`BOOL`| `` |  |
| `s_bExeWriteByName` |`BOOL`| `` |  |
| `s_nCounterError` |`LINT`| `` | / -- Statistics |
| `s_nCounterRead` |`LINT`| `` |  |
| `s_nCounterWrite` |`LINT`| `` |  |


## Methods

<details>
<summary><strong>_m_SetErrorCode</strong></summary>

Set error code

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bStaError` | `BOOL` | INPUT |  |
| `i_nErrorCode` | `UDINT` | INPUT |  |

</details>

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

