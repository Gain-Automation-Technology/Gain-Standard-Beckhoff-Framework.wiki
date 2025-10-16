
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_XML (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/XML/FB_XML.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/XML/FB_XML.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Outputs](#outputs)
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


## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaReading` |`BOOL`| `` | Busy reading XML |
| `q_bStaWriting` |`BOOL`| `` | Busy writing XML |
| `q_bStaError` |`BOOL`| `` | Error status |
| `q_nErrorCode` |`UDINT`| `` | TC3 XML error code |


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

