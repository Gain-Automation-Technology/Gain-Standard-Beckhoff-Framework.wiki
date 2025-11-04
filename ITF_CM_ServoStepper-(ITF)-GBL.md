
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# ITF_CM_ServoStepper (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoStepper/_DUTs/ITF_CM_ServoStepper.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_ServoStepper/_DUTs/ITF_CM_ServoStepper.TcIO)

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
    class ITF_CM_ServoStepper interfaceClass
```

## Properties

<details>
<summary><strong>p_itfConfig</strong> : <a href="ITF_CM_ServoStepper_Config-%28ITF%29-GBL">ITF_CM_ServoStepper_Config</a></summary>

Gets the interface to the configuration

```st
PROPERTY p_itfConfig : ITF_CM_ServoStepper_Config
```

**Access:** Read

</details>

