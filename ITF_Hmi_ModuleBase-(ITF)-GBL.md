
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# ITF_Hmi_ModuleBase (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/HMI/HMI_Base/_DUTs/ITF_Hmi_ModuleBase.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/HMI/HMI_Base/_DUTs/ITF_Hmi_ModuleBase.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_Hmi_ModuleBase {
        <<interface>>
        +m_AddHmi() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_Hmi_ModuleBase interfaceClass
```

## Methods

<details>
<summary><strong>m_AddHmi</strong> → BOOL</summary>

Method to add HMI

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | [ITF_Hmi_Base](ITF_Hmi_Base-%28ITF%29-GBL) | INPUT | Hmi interface |

#### Returns
**BOOL**
</details>

