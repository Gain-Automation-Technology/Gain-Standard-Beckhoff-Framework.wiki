
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Valve_Base_Statistics (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Statistics/ITF_CM_Valve_Base_Statistics.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Statistics/ITF_CM_Valve_Base_Statistics.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Valve_Base_Statistics {
        <<interface>>
        +p_nCntOff : ULINT
        +p_nCntOn : ULINT
        +p_nCntRelease : ULINT
        +m_IncOff()
        +m_IncOn()
        +m_IncRelease()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Valve_Base_Statistics:::interfaceClass
```

## Methods

<details>
<summary><strong>m_IncOff</strong></summary>

Auto-generated description for IncOff.

</details>

<details>
<summary><strong>m_IncOn</strong></summary>

Auto-generated description for IncOn.

</details>

<details>
<summary><strong>m_IncRelease</strong></summary>

Auto-generated description for IncRelease.

</details>

## Properties

<details>
<summary><strong>p_nCntOff</strong> : ULINT</summary>

```st
PROPERTY p_nCntOff : ULINT
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_nCntOn</strong> : ULINT</summary>

```st
PROPERTY p_nCntOn : ULINT
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_nCntRelease</strong> : ULINT</summary>

```st
PROPERTY p_nCntRelease : ULINT
```

**Access:** Read/Write

</details>

