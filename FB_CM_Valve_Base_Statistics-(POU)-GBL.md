
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Statistics/FB_CM_Valve_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Statistics/FB_CM_Valve_Base_Statistics.TcPOU)

# FB_CM_Valve_Base_Statistics (FUNCTION_BLOCK)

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
        +s_nCntOn : ULINT
        +s_nCntOff : ULINT
        +s_nCntRelease : ULINT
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

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_IncCntFaults | Method |  | FB_CM_Base_Statistics | Inc cnt faults |
| m_IncOff | Method |  | FB_CM_Valve_Base_Statistics | Inc off |
| m_IncOn | Method |  | FB_CM_Valve_Base_Statistics | Inc on |
| m_IncRelease | Method |  | FB_CM_Valve_Base_Statistics | Inc release |
| m_Main | Method |  | FB_Base | Main method of the FB |
| m_Reset | Method |  | FB_CM_Valve_Base_Statistics | Reset state |
| p_nCntFaults | Property |  | FB_CM_Base_Statistics | Get/Set configuration |
| p_nCntOff | Property | = &#39;call&#39;} | FB_CM_Valve_Base_Statistics |  |
| p_nCntOn | Property | = &#39;call&#39;} | FB_CM_Valve_Base_Statistics |  |
| p_nCntRelease | Property | = &#39;call&#39;} | FB_CM_Valve_Base_Statistics |  |
| p_sInstancePath | Property | = &#39;call&#39;} | FB_Base |  |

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
