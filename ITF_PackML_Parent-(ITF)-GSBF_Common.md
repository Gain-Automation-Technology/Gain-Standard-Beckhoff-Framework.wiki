
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_PackML_Parent (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ITF_PackML_Parent.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ITF_PackML_Parent.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_PackML_Parent {
        <<interface>>
        +p_bStaEnabled : BOOL
        +p_itfStatusManager : ITF_PackML_StatusManager
        +m_AddChild() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_PackML_Parent:::interfaceClass
```

## Methods

<details>
<summary><strong>m_AddChild</strong> → BOOL</summary>

Add PackML child to list at PackML parent

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfChild` | [ITF_PackML_Child](ITF_PackML_Child-%28ITF%29-GSBF_Common) | INPUT |  |

#### Returns
**BOOL**
</details>

## Properties

<details>
<summary><strong>p_bStaEnabled</strong> : BOOL</summary>

```st
PROPERTY p_bStaEnabled : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfStatusManager</strong> : <a href="ITF_PackML_StatusManager-%28ITF%29-GSBF_Common">ITF_PackML_StatusManager</a></summary>

```st
PROPERTY p_itfStatusManager : ITF_PackML_StatusManager
```

**Access:** Read

</details>

