
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Base_Statistics (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Base/_Statistics/ITF_CM_Base_Statistics.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Base/_Statistics/ITF_CM_Base_Statistics.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Base_Statistics {
        <<interface>>
        +p_nCntFaults : ULINT
        +m_IncCntFaults()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Base_Statistics:::interfaceClass
```

## Methods

<details>
<summary><strong>m_IncCntFaults</strong></summary>

Auto-generated description for IncCntFaults.

</details>

## Properties

<details>
<summary><strong>p_nCntFaults</strong> : ULINT</summary>

Get/Set configuration

```st
PROPERTY p_nCntFaults : ULINT
```

**Access:** Read/Write

</details>

