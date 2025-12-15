
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_Light_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/Light/_Config/ITF_Light_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/Light/_Config/ITF_Light_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_Light_Config {
        <<interface>>
        +p_itfLight : ITF_DigitalOutput_Config
        +p_tmCfgFlashTimeOff : Time
        +p_tmCfgFlashTimeOn : Time
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_Light_Config:::interfaceClass
```

## Properties

<details>
<summary><strong>p_itfLight</strong> : <a href="ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common">ITF_DigitalOutput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfLight : ITF_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmCfgFlashTimeOff</strong> : Time</summary>

Get/Set configuration

```st
PROPERTY p_tmCfgFlashTimeOff : Time
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmCfgFlashTimeOn</strong> : Time</summary>

Get/Set configuration

```st
PROPERTY p_tmCfgFlashTimeOn : Time
```

**Access:** Read/Write

</details>

