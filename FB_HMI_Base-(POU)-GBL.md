

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_HMI_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/HMI/HMI_Base/FB_HMI_Base.TcPOU](GBL/POUs/5_Auxiliary/HMI/HMI_Base/FB_HMI_Base.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_HMI_Base {
        +m_HmiControl()
        +m_HmiUpdateStates()
        +m_Main() : FB_Base
        +p_sInstancePath : FB_Base
        +i_itfModule : ITF_Hmi_ModuleBase
    }

    class FB_Base {
    }

    FB_HMI_Base --|> FB_Base : extends

    class ITF_Hmi_Base {
        <<interface>>
    }

    FB_HMI_Base ..|> ITF_Hmi_Base : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_HMI_Base | m_HmiControl | Method | Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables. |
| FB_HMI_Base | m_HmiUpdateStates | Method | Write relevant status/data towards HMI. |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_itfModule` | `ITF_Hmi_ModuleBase` | `` | Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented |




## Methods

<details>
<summary><strong>m_HmiControl</strong></summary>

Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables.
</details>
<details>
<summary><strong>m_HmiUpdateStates</strong></summary>

Write relevant status/data towards HMI.
</details>
<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
