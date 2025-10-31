
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Base/FB_BaseExt.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Base/FB_BaseExt.TcPOU)

# FB_BaseExt (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_BaseExt {
        +m_Main() : FB_Base
        +p_sInstancePath : FB_Base
        +s_bInitInterfacesDone : BOOL
        +s_itfStatistics_fbBase : ITF_BaseExt_Statistics
        +s_fbStatistics_fbBase : FB_BaseExt_Statistics
        +s_itfConfig_fbBase : ITF_BaseExt_Config
        +s_fbConfig_fbBase : FB_BaseExt_Config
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
| m_Main | Method |  | FB_Base | Main method of the FB |
| p_sInstancePath | Property | = &#39;call&#39;} | FB_Base |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
