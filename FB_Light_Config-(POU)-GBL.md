# FB_Light_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/Light/_Config/FB_Light_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/Light/_Config/FB_Light_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_Light_Config {
        +m_AddHmi(): BOOL
        +p_itfLight
        +p_tmCfgFlashTimeOff
        +p_tmCfgFlashTimeOn
    }

    class FB_BaseExt_Config {
    }

    FB_Light_Config --|> FB_BaseExt_Config : extends

    class ITF_Light_Config {
        <<interface>>
    }

    FB_Light_Config ..|> ITF_Light_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_Light_Config`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfLight` |`ITF_DigitalOutput_Config`| `` | Config for digital output light |
| `s_tmCfgFlashTimeOn` |`TIME`| `T#500MS` | Time flash on |
| `s_tmCfgFlashTimeOff` |`TIME`| `T#500MS` | Time flash off |


## Properties

<details>
<summary><strong>p_itfLight</strong></summary>

```st
PROPERTY p_itfLight
```

</details>

<details>
<summary><strong>p_tmCfgFlashTimeOff</strong></summary>

```st
PROPERTY p_tmCfgFlashTimeOff
```

</details>

<details>
<summary><strong>p_tmCfgFlashTimeOn</strong></summary>

```st
PROPERTY p_tmCfgFlashTimeOn
```

</details>

