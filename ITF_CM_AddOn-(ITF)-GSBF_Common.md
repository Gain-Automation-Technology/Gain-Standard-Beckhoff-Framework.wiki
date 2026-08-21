
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_AddOn (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/AddOn/_DUTs/ITF_CM_AddOn.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/AddOn/_DUTs/ITF_CM_AddOn.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_AddOn {
        <<interface>>
        +m_Main()
        +m_SetHost() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_AddOn:::interfaceClass
```

## Methods

<details>
<summary><strong>m_Main</strong></summary>

Auto-generated description for Main.

</details>

<details>
<summary><strong>m_SetHost</strong> → BOOL</summary>

Method to set the host control module of the addon

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfCM_Host` | [ITF_CM_Base](ITF_CM_Base-%28ITF%29-GSBF_Common) | INPUT | Interface to the host control module |

#### Returns
**BOOL**
</details>

