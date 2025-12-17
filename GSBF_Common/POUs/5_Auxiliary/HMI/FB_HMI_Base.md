
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/HMI/HMI_Base/FB_HMI_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/HMI/HMI_Base/FB_HMI_Base.TcPOU)


# FB_HMI_Base (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

FunctionBlock to control, update statusses for HMI and to link an HMI block to a CM, EM, Unit or other function which has ITF_Hmi_ModuleBase implemented.

## Class Diagram
```mermaid
classDiagram
    class FB_HMI_Base {
        +i_itfModule : ITF_Hmi_ModuleBase
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_HmiControl()
        +m_HmiUpdateStates()
        +m_Main() [FB_Base]
    }

    class FB_Base {
    }

    FB_HMI_Base --|> FB_Base : extends

    class ITF_Hmi_Base {
        <<interface>>
    }

    FB_HMI_Base ..|> ITF_Hmi_Base : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfModule` | `ITF_Hmi_ModuleBase` |  | Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented |









## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_HmiControl</strong></summary>

Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bAlwControl` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_HmiUpdateStates</strong></summary>

Write relevant status/data towards HMI.
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="GSBF_Common/POUs/5_Auxiliary/Base/FB_Base">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
