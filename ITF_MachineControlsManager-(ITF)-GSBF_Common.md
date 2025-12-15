
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_MachineControlsManager (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/ITF_MachineControlsManager.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/ITF_MachineControlsManager.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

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

## Methods

<details>
<summary><strong>m_AddHmi</strong> → BOOL</summary>

Method to add HMI
Hmi interface

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | [ITF_Hmi_Base](ITF_Hmi_Base-%28ITF%29-GSBF_Common) | INPUT | Hmi interface |

#### Returns
**BOOL**
</details>

## Properties

<details>
<summary><strong>p_bReqStart</strong> : BOOL</summary>

```st
PROPERTY p_bReqStart : BOOL
```

**Access:** Write

</details>

<details>
<summary><strong>p_bReqStop</strong> : BOOL</summary>

```st
PROPERTY p_bReqStop : BOOL
```

**Access:** Write

</details>

<details>
<summary><strong>p_eActMode</strong> : <a href="E_PackML_Mode-%28DUT%29-GSBF_Common">E_PackML_Mode</a></summary>

```st
PROPERTY p_eActMode : E_PackML_Mode
```

**Access:** Read

</details>

<details>
<summary><strong>p_eActState</strong> : <a href="E_PackML_State-%28DUT%29-GSBF_Common">E_PackML_State</a></summary>

```st
PROPERTY p_eActState : E_PackML_State
```

**Access:** Read

</details>

<details>
<summary><strong>p_eReqMode</strong> : <a href="E_PackML_Mode-%28DUT%29-GSBF_Common">E_PackML_Mode</a></summary>

```st
PROPERTY p_eReqMode : E_PackML_Mode
```

**Access:** Write

</details>

<details>
<summary><strong>p_itfConfig</strong> : <a href="ITF_MachineControlsManager_Config-%28ITF%29-GSBF_Common">ITF_MachineControlsManager_Config</a></summary>

Gets the interface to the configuration

```st
PROPERTY p_itfConfig : ITF_MachineControlsManager_Config
```

**Access:** Read

</details>

