
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_StackLight_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/StackLight/_Config/ITF_StackLight_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/StackLight/_Config/ITF_StackLight_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_StackLight_Config {
        <<interface>>
        +p_itfDoHorn : ITF_DigitalOutput_Config
        +p_itfDoStackLight_Blue : ITF_DigitalOutput_Config
        +p_itfDoStackLight_Green : ITF_DigitalOutput_Config
        +p_itfDoStackLight_Orange : ITF_DigitalOutput_Config
        +p_itfDoStackLight_Red : ITF_DigitalOutput_Config
        +p_itfDoStackLight_White : ITF_DigitalOutput_Config
        +p_tmStackLight_FlashTime : Time
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_StackLight_Config:::interfaceClass
```

## Properties

<details>
<summary><strong>p_itfDoHorn</strong> : <a href="ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common">ITF_DigitalOutput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfDoHorn : ITF_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfDoStackLight_Blue</strong> : <a href="ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common">ITF_DigitalOutput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfDoStackLight_Blue : ITF_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfDoStackLight_Green</strong> : <a href="ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common">ITF_DigitalOutput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfDoStackLight_Green : ITF_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfDoStackLight_Orange</strong> : <a href="ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common">ITF_DigitalOutput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfDoStackLight_Orange : ITF_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfDoStackLight_Red</strong> : <a href="ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common">ITF_DigitalOutput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfDoStackLight_Red : ITF_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfDoStackLight_White</strong> : <a href="ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common">ITF_DigitalOutput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfDoStackLight_White : ITF_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmStackLight_FlashTime</strong> : Time</summary>

Get/Set configuration

```st
PROPERTY p_tmStackLight_FlashTime : Time
```

**Access:** Read/Write

</details>

