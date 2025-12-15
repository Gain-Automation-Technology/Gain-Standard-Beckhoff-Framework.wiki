
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_AnalogOutput (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/_DUTs/ITF_AnalogOutput.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/_DUTs/ITF_AnalogOutput.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_AnalogOutput {
        <<interface>>
        +p_fStaValueRaw : LREAL
        +p_fValue : LREAL
        +p_itfConfig : ITF_AnalogOutput_Config
        +m_ForceOff() BOOL
        +m_ForceOn() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_AnalogOutput:::interfaceClass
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
| `i_fValue` | `LREAL` | INPUT |  |

#### Returns
**BOOL** - s BOOL).
</details>

## Properties

<details>
<summary><strong>p_fStaValueRaw</strong> : LREAL</summary>

Raw value of analogue output

```st
PROPERTY p_fStaValueRaw : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fValue</strong> : LREAL</summary>

Output data value in engineering units

```st
PROPERTY p_fValue : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfConfig</strong> : ITF_AnalogOutput_Config</summary>

Gets the interface to the configuration

```st
PROPERTY p_itfConfig : ITF_AnalogOutput_Config
```

**Access:** Read

</details>

