
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/FB_MachineControlsManager.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/FB_MachineControlsManager.TcPOU)


# FB_MachineControlsManager (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

Machine controls manager with methods for start, stop and reset

## Class Diagram
```mermaid
classDiagram
    class FB_MachineControlsManager {
        +i_itfModule : ITF_Module_PackML
        +p_bReset : BOOL
        +p_eActMode : E_PackML_Mode
        +p_eActState : E_PackML_State
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
        +m_ReqReset()
        +m_ReqStart() : BOOL
        +m_ReqStop() : BOOL
        +m_SetReqMode() : BOOL
    }

    class FB_BaseExt {
    }

    FB_MachineControlsManager --|> FB_BaseExt : extends

    class ITF_MachineControlsManager {
        <<interface>>
    }

    FB_MachineControlsManager ..|> ITF_MachineControlsManager : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfModule` | `ITF_Module_PackML` |  | Module interface |











## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bReset` | `BOOL` |  | Reset pulse (1 s). |
| `p_eActMode` | `E_PackML_Mode` |  | Actual PackML mode. |
| `p_eActState` | `E_PackML_State` |  | Actual PackML state. |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the Manager.
</details>
<details>
<summary><strong>m_ReqReset</strong></summary>

Auto-generated description for ReqReset.
</details>
<details>
<summary><strong>m_ReqStart</strong> → BOOL</summary>

Auto-generated description for ReqStart (returns BOOL).
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ReqStop</strong> → BOOL</summary>

Auto-generated description for ReqStop (returns BOOL).
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_SetReqMode</strong> → BOOL</summary>

Auto-generated description for SetReqMode (returns BOOL).
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eReqMode` | `E_PackML_Mode` | INPUT | Request mode |
#### Returns
**BOOL**
</details>
