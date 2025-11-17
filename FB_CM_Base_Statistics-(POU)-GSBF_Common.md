
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics.TcPOU)

# FB_CM_Base_Statistics (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_Base_Statistics {
        +m_IncCntFaults()
        +m_Reset()
        +m_Main() : FB_Base
        +p_nCntFaults
        +p_sInstancePath : FB_Base
        +s_nCntFaults : ULINT
    }

    class FB_BaseExt_Statistics {
    }

    FB_CM_Base_Statistics --|> FB_BaseExt_Statistics : extends

    class ITF_CM_Base_Statistics {
        <<interface>>
    }

    FB_CM_Base_Statistics ..|> ITF_CM_Base_Statistics : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_IncCntFaults | Method |  | FB_CM_Base_Statistics | Inc cnt faults |
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| m_Reset | Method |  | FB_CM_Base_Statistics | Reset state |
| p_nCntFaults | Property | ULINT | FB_CM_Base_Statistics | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Statistics](FB_BaseExt_Statistics-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_nCntFaults` | `ULINT` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_nCntFaults` | `ULINT` | FB_CM_Base_Statistics | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_IncCntFaults</strong></summary>

Inc cnt faults
</details>
<details>
<summary><strong>m_Reset</strong></summary>

Reset state
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
