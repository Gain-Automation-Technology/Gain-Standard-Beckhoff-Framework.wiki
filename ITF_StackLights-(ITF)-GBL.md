
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# ITF_StackLights (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/StackLight/_DUTs/ITF_StackLights.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/StackLight/_DUTs/ITF_StackLights.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_StackLights {
        <<interface>>
        +p_itfConfig : ITF_StackLight_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_StackLights interfaceClass
```

## Properties

<details>
<summary><strong>p_itfConfig</strong> : <a href="ITF_StackLight_Config-%28ITF%29-GBL">ITF_StackLight_Config</a></summary>

Gets the interface to the configuration

```st
PROPERTY p_itfConfig : ITF_StackLight_Config
```

**Access:** Read

</details>

