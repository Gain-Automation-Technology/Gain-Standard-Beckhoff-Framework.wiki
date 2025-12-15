
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ServoStepper (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoStepper/_DUTs/ITF_CM_ServoStepper.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoStepper/_DUTs/ITF_CM_ServoStepper.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ServoStepper {
        <<interface>>
        +p_itfConfig : ITF_CM_ServoStepper_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ServoStepper:::interfaceClass
```

## Properties

<details>
<summary><strong>p_itfConfig</strong> : <a href="ITF_CM_ServoStepper_Config-%28ITF%29-GSBF_Common">ITF_CM_ServoStepper_Config</a></summary>

Gets the interface to the configuration

```st
PROPERTY p_itfConfig : ITF_CM_ServoStepper_Config
```

**Access:** Read

</details>

