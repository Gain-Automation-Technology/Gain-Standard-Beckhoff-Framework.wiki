
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_DigitalInput_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_Config/ITF_DigitalInput_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_Config/ITF_DigitalInput_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_DigitalInput_Config {
        <<interface>>
        +p_bCfgInvert : Bool
        +p_tmOffDelay : Time
        +p_tmOnDelay : Time
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_DigitalInput_Config:::interfaceClass
```

## Properties

<details>
<summary><strong>p_bCfgInvert</strong> : Bool</summary>

Get/Set configuration

```st
PROPERTY p_bCfgInvert : Bool
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmOffDelay</strong> : Time</summary>

Get/Set configuration

```st
PROPERTY p_tmOffDelay : Time
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmOnDelay</strong> : Time</summary>

Get/Set configuration

```st
PROPERTY p_tmOnDelay : Time
```

**Access:** Read/Write

</details>

