# FB_DigitalOutput_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalOutput/_Config/FB_DigitalOutput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalOutput/_Config/FB_DigitalOutput_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_DigitalOutput_Config {
        +m_AddHmi(): BOOL
        +p_bCfgInvert
    }

    class FB_Base {
    }

    FB_DigitalOutput_Config --|> FB_Base : extends

    class ITF_DigitalOutput_Config {
        <<interface>>
    }

    FB_DigitalOutput_Config ..|> ITF_DigitalOutput_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_DigitalOutput_Config`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgInvert` |`BOOL`| `FALSE` | configuration: invert the input |


## Properties

<details>
<summary><strong>p_bCfgInvert</strong></summary>

```st
PROPERTY p_bCfgInvert
```

</details>

