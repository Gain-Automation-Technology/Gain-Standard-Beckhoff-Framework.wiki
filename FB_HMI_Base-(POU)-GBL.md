
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/HMI/HMI_Base/FB_HMI_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/HMI/HMI_Base/FB_HMI_Base.TcPOU)

# FB_HMI_Base (FUNCTION_BLOCK)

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
        +s_nIndex : UINT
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

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [i_itfModule](ITF_Hmi_ModuleBase-%28ITF%29-GBL) | Input | ITF_Hmi_ModuleBase | FB_HMI_Base | Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented |
| m_HmiControl | Method |  | FB_HMI_Base | Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables. |
| m_HmiUpdateStates | Method |  | FB_HMI_Base | Write relevant status/data towards HMI. |
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_itfModule` | [ITF_Hmi_ModuleBase](ITF_Hmi_ModuleBase-%28ITF%29-GBL) | `` | Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented |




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
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
