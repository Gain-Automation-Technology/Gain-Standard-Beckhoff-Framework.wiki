
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/FileHandling/FB_CreateDirectory/FB_CreateDirectory.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/FileHandling/FB_CreateDirectory/FB_CreateDirectory.TcPOU)

# FB_CreateDirectory (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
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


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_CreateDirectory | Method | BOOL | FB_CreateDirectory | Create directory |
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)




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
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
