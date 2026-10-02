[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/2_Units/Base/_DUTs/ITF_UN_PackML_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/2_Units/Base/_DUTs/ITF_UN_PackML_Base.TcIO)


# ITF_UN_PackML_Base (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_UN_PackML_Base {
        <<interface>>
        +p_itfPackML_Parent : ITF_PackML_StatusManager
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_UN_PackML_Base:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfPackML_Parent` | [ITF_PackML_StatusManager](ITF_PackML_StatusManager-%28ITF%29-GSBF_Common) | Interface to the packML parent status manager |
