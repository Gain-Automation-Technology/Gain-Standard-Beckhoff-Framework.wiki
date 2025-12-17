
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/FileHandling/FB_CreateDirectory/FB_CreateDirectory.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/FileHandling/FB_CreateDirectory/FB_CreateDirectory.TcPOU)


# FB_CreateDirectory (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CreateDirectory {
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_CreateDirectory() : BOOL
        +m_Main() [FB_Base]
    }

    class FB_Base {
    }

    FB_CreateDirectory --|> FB_Base : extends
```










## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_CreateDirectory</strong> → BOOL</summary>

Auto-generated description for CreateDirectory (returns BOOL).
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
<summary><strong>m_Main <em>(inherited from <a href="GSBF_Common/POUs/5_Auxiliary/Base/FB_Base">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
