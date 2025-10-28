

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_BaseExt_Statistics (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Base/_Statistics/FB_BaseExt_Statistics.TcPOU](GBL/POUs/5_Auxiliary/Base/_Statistics/FB_BaseExt_Statistics.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_BaseExt_Statistics {
        +m_Reset()
        +m_Main() : FB_Base
        +p_sInstancePath : FB_Base
    }

    class FB_Base {
    }

    FB_BaseExt_Statistics --|> FB_Base : extends

    class ITF_BaseExt_Statistics {
        <<interface>>
    }

    FB_BaseExt_Statistics ..|> ITF_BaseExt_Statistics : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_BaseExt_Statistics | m_Reset | Method | Reset state |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Reset</strong></summary>

Reset state
</details>
<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
