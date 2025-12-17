
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_PackML_Child (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ITF_PackML_Child.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ITF_PackML_Child.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_PackML_Child {
        <<interface>>
        +m_SetChildCommand() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_PackML_Child:::interfaceClass
```

## Methods

<details>
<summary><strong>m_SetChildCommand</strong> → BOOL</summary>

Auto-generated description for SetChildCommand (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eReqMode` | [E_PackML_Mode](GSBF_Common/DUTs/E_PackML_Mode) | INPUT |  |
| `i_stCntrlCmdBits` | [ST_PackML_CntrlCmdBits](GSBF_Common/DUTs/ST_PackML_CntrlCmdBits) | INPUT |  |
| `i_bAlwStateChange` | `BOOL` | INPUT |  |

#### Returns
**BOOL** - s BOOL).
</details>

