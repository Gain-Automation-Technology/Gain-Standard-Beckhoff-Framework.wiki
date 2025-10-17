
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_BaseExt_Statistics (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Base/_Statistics/FB_BaseExt_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Base/_Statistics/FB_BaseExt_Statistics.TcPOU)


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
### Interfaces/Implements

- Implements: `ITF_BaseExt_Statistics`


## Methods

<details>
<summary><strong>m_Reset</strong></summary>

Reset state

</details>

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB

</details>

