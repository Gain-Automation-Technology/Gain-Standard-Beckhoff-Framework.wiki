[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Base/_Statistics/ITF_CM_Base_Statistics.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Base/_Statistics/ITF_CM_Base_Statistics.TcIO)


# ITF_CM_Base_Statistics (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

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

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_nCntFaults` | `ULINT` | Get/Set configuration |
## Methods

<details>
<summary><strong>m_IncCntFaults</strong></summary>

Auto-generated description for IncCntFaults.

</details>

