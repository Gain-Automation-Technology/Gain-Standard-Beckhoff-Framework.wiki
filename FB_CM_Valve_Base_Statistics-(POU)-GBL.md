

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_CM_Valve_Base_Statistics (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Statistics/FB_CM_Valve_Base_Statistics.TcPOU](GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Statistics/FB_CM_Valve_Base_Statistics.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_Valve_Base_Statistics {
        +m_IncOff()
        +m_IncOn()
        +m_IncRelease()
        +m_Reset()
        +m_IncCntFaults() : FB_CM_Base_Statistics
        +m_Main() : FB_Base
        +p_nCntOff
        +p_nCntOn
        +p_nCntRelease
        +p_nCntFaults : FB_CM_Base_Statistics
        +p_sInstancePath : FB_Base
    }

    class FB_CM_Base_Statistics {
    }

    FB_CM_Valve_Base_Statistics --|> FB_CM_Base_Statistics : extends

    class ITF_CM_Valve_Base_Statistics {
        <<interface>>
    }

    FB_CM_Valve_Base_Statistics ..|> ITF_CM_Valve_Base_Statistics : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CM_Valve_Base_Statistics | m_IncOff | Method | Inc off |
| FB_CM_Valve_Base_Statistics | m_IncOn | Method | Inc on |
| FB_CM_Valve_Base_Statistics | m_IncRelease | Method | Inc release |
| FB_CM_Valve_Base_Statistics | m_Reset | Method | Reset state |
| FB_CM_Valve_Base_Statistics | p_nCntOff | Property |  |
| FB_CM_Valve_Base_Statistics | p_nCntOn | Property |  |
| FB_CM_Valve_Base_Statistics | p_nCntRelease | Property |  |
| FB_CM_Base_Statistics | m_IncCntFaults | Method | Inc cnt faults |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_CM_Base_Statistics | p_nCntFaults | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_IncOff</strong></summary>

Inc off
</details>
<details>
<summary><strong>m_IncOn</strong></summary>

Inc on
</details>
<details>
<summary><strong>m_IncRelease</strong></summary>

Inc release
</details>
<details>
<summary><strong>m_Reset</strong></summary>

Reset state
</details>
<details>
<summary><strong>m_IncCntFaults <em>(inherited from FB_CM_Base_Statistics)</em></strong></summary>

Inc cnt faults
</details>
<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
