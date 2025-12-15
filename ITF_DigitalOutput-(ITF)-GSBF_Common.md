
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_DigitalOutput (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_DUTs/ITF_DigitalOutput.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_DUTs/ITF_DigitalOutput.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_DigitalOutput {
        <<interface>>
        +p_bValue : BOOL
        +p_itfConfig : ITF_DigitalOutput_Config
        +m_ForceOff() BOOL
        +m_ForceOn() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_DigitalOutput:::interfaceClass
```

## Methods

<details>
<summary><strong>m_ForceOff</strong> → BOOL</summary>

Auto-generated description for ForceOff (returns BOOL).

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_ForceOn</strong> → BOOL</summary>

Auto-generated description for ForceOn (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bValue` | `BOOL` | INPUT |  |

#### Returns
**BOOL** - s BOOL).
</details>

## Properties

<details>
<summary><strong>p_bValue</strong> : BOOL</summary>

Requested value for output (can be inverted)

```st
PROPERTY p_bValue : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfConfig</strong> : <a href="ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common">ITF_DigitalOutput_Config</a></summary>

Gets the interface to the configuration

```st
PROPERTY p_itfConfig : ITF_DigitalOutput_Config
```

**Access:** Read

</details>

