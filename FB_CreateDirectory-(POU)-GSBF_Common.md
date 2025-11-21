
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/FileHandling/FB_CreateDirectory/FB_CreateDirectory.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/FileHandling/FB_CreateDirectory/FB_CreateDirectory.TcPOU)


# FB_CreateDirectory (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CreateDirectory {
        +m_CreateDirectory()
        +m_Main() : FB_Base
        +p_sInstancePath : FB_Base
    }

    class FB_Base {
    }

    FB_CreateDirectory --|> FB_Base : extends
```







## Inputs
| Method | Name | Type | Description |
| ------ | ---- | ---- | ----------- |
| `m_CreateDirectory` | `i_bCmdExecute` | `BOOL` |  |
| `m_CreateDirectory` | `i_sPath` | `STRING` |  |
| `m_CreateDirectory` | `i_tAmsNetId` | `T_AmsNetID` |  |



## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_CreateDirectory</strong> → BOOL</summary>

Create directory
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_sPath` | `STRING` | INPUT |  |
| `i_tAmsNetId` | `T_AmsNetID` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
