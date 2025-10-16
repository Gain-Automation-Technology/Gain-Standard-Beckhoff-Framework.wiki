# FB_PushButtonLight_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/PushButtonLight/_Config/FB_PushButtonLight_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/PushButtonLight/_Config/FB_PushButtonLight_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_PushButtonLight_Config {
        +m_AddHmi(): BOOL
        +p_itfLight
        +p_itfPushButton
    }

    class FB_BaseExt_Config {
    }

    FB_PushButtonLight_Config --|> FB_BaseExt_Config : extends

    class ITF_PushButtonLight_Config {
        <<interface>>
    }

    FB_PushButtonLight_Config ..|> ITF_PushButtonLight_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_PushButtonLight_Config`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfPushButton` |`ITF_DigitalInput_Config`| `` | Config for digital input push button |
| `s_itfLIght` |`ITF_Light_Config`| `` | Config for light output |


## Properties

<details>
<summary><strong>p_itfLight</strong></summary>

```st
PROPERTY p_itfLight
```

</details>

<details>
<summary><strong>p_itfPushButton</strong></summary>

```st
PROPERTY p_itfPushButton
```

</details>

