
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_UN_PackML_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/2_Units/Base/_DUTs/ITF_UN_PackML_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/2_Units/Base/_DUTs/ITF_UN_PackML_Base.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_UN_PackML_Base {
        <<interface>>
        +p_rstStaPackML : REFERENCE TO ST_PackML_Status
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_UN_PackML_Base interfaceClass
```

## Properties

<details>
<summary><strong>p_rstStaPackML</strong> : <a href="ST_PackML_Status-%28DUT%29-GSBF_Common">REFERENCE TO ST_PackML_Status</a></summary>

```st
PROPERTY p_rstStaPackML : REFERENCE TO ST_PackML_Status
```

**Access:** Read

</details>

