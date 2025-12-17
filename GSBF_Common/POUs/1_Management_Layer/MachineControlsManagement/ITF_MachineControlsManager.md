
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
        +p_bReqStart : BOOL
        +p_bReqStop : BOOL
        +p_eActMode : E_PackML_Mode
        +p_eActState : E_PackML_State
        +p_eReqMode : E_PackML_Mode
        +p_itfConfig : ITF_MachineControlsManager_Config
        +m_AddHmi() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_MachineControlsManager:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bReqStart` | `BOOL` |  |
| `p_bReqStop` | `BOOL` |  |
| `p_eActMode` | [E_PackML_Mode](GSBF_Common/DUTs/E_PackML_Mode) |  |
| `p_eActState` | [E_PackML_State](GSBF_Common/DUTs/E_PackML_State) |  |
| `p_eReqMode` | [E_PackML_Mode](GSBF_Common/DUTs/E_PackML_Mode) |  |
| `p_itfConfig` | [ITF_MachineControlsManager_Config](GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_Config/ITF_MachineControlsManager_Config) | Gets the interface to the configuration |
## Methods

<details>
<summary><strong>m_AddHmi</strong> → BOOL</summary>

Method to add HMI
Hmi interface

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | [ITF_Hmi_Base](GSBF_Common/POUs/5_Auxiliary/HMI/HMI_Base/_DUTs/ITF_Hmi_Base) | INPUT | Hmi interface |

#### Returns
**BOOL**
</details>

