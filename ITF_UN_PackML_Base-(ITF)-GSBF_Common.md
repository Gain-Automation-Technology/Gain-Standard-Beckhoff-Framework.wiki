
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
        +p_itfPackML_Parent : ITF_PackML_StatusManager
        +p_rstCommand : Reference to ST_PackML_Command
        +p_rstStaPackML : REFERENCE TO ST_PackML_Status
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_UN_PackML_Base:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfPackML_Parent` | [ITF_PackML_StatusManager](ITF_PackML_StatusManager-%28ITF%29-GSBF_Common) | Interface to the packML parent status manager |
| `p_rstCommand` | [Reference to ST_PackML_Command](ST_PackML_Command-%28DUT%29-GSBF_Common) | PackML command structure reference. |
| `p_rstStaPackML` | [REFERENCE TO ST_PackML_Status](ST_PackML_Status-%28DUT%29-GSBF_Common) | PackML status structure reference. |
