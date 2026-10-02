[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/ITF_Module_PackML.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/ITF_Module_PackML.TcIO)


# ITF_Module_PackML (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_Module_PackML {
        <<interface>>
        +p_rstCommand : Reference to ST_PackML_Command
        +p_rstStaPackML : REFERENCE TO ST_PackML_Status
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_Module_PackML:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_rstCommand` | [Reference to ST_PackML_Command](ST_PackML_Command-%28DUT%29-GSBF_Common) |  |
| `p_rstStaPackML` | [REFERENCE TO ST_PackML_Status](ST_PackML_Status-%28DUT%29-GSBF_Common) |  |
