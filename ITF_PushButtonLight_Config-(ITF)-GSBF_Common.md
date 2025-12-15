
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_PushButtonLight_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/_Config/ITF_PushButtonLight_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/_Config/ITF_PushButtonLight_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_PushButtonLight_Config {
        <<interface>>
        +p_itfLight : ITF_Light_Config
        +p_itfPushButton : ITF_DigitalInput_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_PushButtonLight_Config:::interfaceClass
```

## Properties

<details>
<summary><strong>p_itfLight</strong> : <a href="ITF_Light_Config-%28ITF%29-GSBF_Common">ITF_Light_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfLight : ITF_Light_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfPushButton</strong> : <a href="ITF_DigitalInput_Config-%28ITF%29-GSBF_Common">ITF_DigitalInput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfPushButton : ITF_DigitalInput_Config
```

**Access:** Read/Write

</details>

