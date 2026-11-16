
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_MachineControlsManager (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/ITF_MachineControlsManager.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/ITF_MachineControlsManager.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_MachineControlsManager {
        <<interface>>
        +p_eActMode : E_PackML_Mode
        +p_eActState : E_PackML_State
        +m_ReqReset()
        +m_ReqStart() BOOL
        +m_ReqStop() BOOL
        +m_SetReqMode() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_MachineControlsManager:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_eActMode` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common) |  |
| `p_eActState` | [E_PackML_State](E_PackML_State-%28DUT%29-GSBF_Common) |  |
## Methods

<details>
<summary><strong>m_ReqReset</strong></summary>

Auto-generated description for ReqReset.

</details>

<details>
<summary><strong>m_ReqStart</strong> → BOOL</summary>

Auto-generated description for ReqStart (returns BOOL).

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_ReqStop</strong> → BOOL</summary>

Auto-generated description for ReqStop (returns BOOL).

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_SetReqMode</strong> → BOOL</summary>

Auto-generated description for SetReqMode (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eReqMode` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common) | INPUT | Request mode |

#### Returns
**BOOL** - s BOOL).
</details>

