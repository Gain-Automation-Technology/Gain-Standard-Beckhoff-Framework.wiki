# FB_DigitalInput_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalInput/_Config/FB_DigitalInput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalInput/_Config/FB_DigitalInput_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_DigitalInput_Config {
        +m_AddHmi(): BOOL
        +p_bCfgInvert
        +p_tmOffDelay
        +p_tmOnDelay
    }

    class FB_BaseExt_Config {
    }

    FB_DigitalInput_Config --|> FB_BaseExt_Config : extends

    class ITF_DigitalInput_Config {
        <<interface>>
    }

    FB_DigitalInput_Config ..|> ITF_DigitalInput_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_DigitalInput_Config`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgInvert` |`BOOL`| `FALSE` | Configuration: invert the input |
| `s_tmOnDelay` |`TIME`| `T#0MS` | Ondelay in ms |
| `s_tmOffDelay` |`TIME`| `T#0MS` | Offdelay in ms |


## Properties

<details>
<summary><strong>p_bCfgInvert</strong></summary>

```st
PROPERTY p_bCfgInvert
```

</details>

<details>
<summary><strong>p_tmOffDelay</strong></summary>

```st
PROPERTY p_tmOffDelay
```

</details>

<details>
<summary><strong>p_tmOnDelay</strong></summary>

```st
PROPERTY p_tmOnDelay
```

</details>

