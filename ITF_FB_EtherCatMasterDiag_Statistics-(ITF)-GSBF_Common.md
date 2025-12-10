
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_FB_EtherCatMasterDiag_Statistics (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_Statistics/ITF_FB_EtherCatMasterDiag_Statistics.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/_Statistics/ITF_FB_EtherCatMasterDiag_Statistics.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_FB_EtherCatMasterDiag_Statistics {
        <<interface>>
        +p_nCntMasterError : ULINT
        +p_nCntSlaveError : ULINT
        +m_IncMasterError()
        +m_IncSlaveError()
        +m_Reset()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_EtherCatMasterDiag_Statistics interfaceClass
```

## Methods

<details>
<summary><strong>m_IncMasterError</strong></summary>

Auto-generated description for IncMasterError.

</details>

<details>
<summary><strong>m_IncSlaveError</strong></summary>

Auto-generated description for IncSlaveError.

</details>

<details>
<summary><strong>m_Reset</strong></summary>

Auto-generated description for Reset.

</details>

## Properties

<details>
<summary><strong>p_nCntMasterError</strong> : ULINT</summary>

Gets the interface to the configuration

```st
PROPERTY p_nCntMasterError : ULINT
```

**Access:** Read

</details>

<details>
<summary><strong>p_nCntSlaveError</strong> : ULINT</summary>

Gets the interface to the configuration

```st
PROPERTY p_nCntSlaveError : ULINT
```

**Access:** Read

</details>

