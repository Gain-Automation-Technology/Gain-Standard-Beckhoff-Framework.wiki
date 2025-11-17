
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/HMI/HMI_Base/FB_HMI_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/HMI/HMI_Base/FB_HMI_Base.TcPOU)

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
| [i_itfModule](ITF_Hmi_ModuleBase-%28ITF%29-GSBF_Common) | Input | ITF_Hmi_ModuleBase | FB_HMI_Base | Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented |
| m_HmiControl | Method |  | FB_HMI_Base | Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables. |
| m_HmiUpdateStates | Method |  | FB_HMI_Base | Write relevant status/data towards HMI. |
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_itfModule` | [ITF_Hmi_ModuleBase](ITF_Hmi_ModuleBase-%28ITF%29-GSBF_Common) | Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented |




## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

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
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
