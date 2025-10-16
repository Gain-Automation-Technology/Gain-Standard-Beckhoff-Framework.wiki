
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_AnalogInput_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogInput/_Config/FB_AnalogInput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/AnalogInput/_Config/FB_AnalogInput_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_AnalogInput_Config {
        +m_AddHmi(): BOOL
        +p_tmFilterTime
    }

    class FB_Analog_Config {
    }

    FB_AnalogInput_Config --|> FB_Analog_Config : extends

    class ITF_AnalogInput_Config {
        <<interface>>
    }

    FB_AnalogInput_Config ..|> ITF_AnalogInput_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Analog_Config](FB_Analog_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_AnalogInput_Config`


## Properties

<details>
<summary><strong>p_tmFilterTime</strong></summary>

```st
PROPERTY p_tmFilterTime
```

</details>

