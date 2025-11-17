
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Base/FB_BaseExt.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Base/FB_BaseExt.TcPOU)

# FB_BaseExt (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_BaseExt {
        +m_Main() : FB_Base
        +p_sInstancePath : FB_Base
        +s_bInitInterfacesDone : BOOL
        +s_itfStatistics_fbBaseExt : ITF_BaseExt_Statistics
        +s_fbStatistics_fbBaseExt : FB_BaseExt_Statistics
        +s_itfConfig_fbBaseExt : ITF_BaseExt_Config
        +s_fbConfig_fbBaseExt : FB_BaseExt_Config
    }

    class FB_Base {
    }

    FB_BaseExt --|> FB_Base : extends

    class ITF_Base {
        <<interface>>
    }

    FB_BaseExt ..|> ITF_Base : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_bInitInterfacesDone` | `BOOL` |  |
| `s_itfStatistics_fbBaseExt` | [ITF_BaseExt_Statistics](ITF_BaseExt_Statistics-%28ITF%29-GSBF_Common) | Statistics |
| `s_fbStatistics_fbBaseExt` | [FB_BaseExt_Statistics](FB_BaseExt_Statistics-%28POU%29-GSBF_Common) |  |
| `s_itfConfig_fbBaseExt` | [ITF_BaseExt_Config](ITF_BaseExt_Config-%28ITF%29-GSBF_Common) | Config |
| `s_fbConfig_fbBaseExt` | [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GSBF_Common) |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
