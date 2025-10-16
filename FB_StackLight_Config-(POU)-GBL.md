# FB_StackLight_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_StackLight_Config {
        +m_AddHmi(): BOOL
        +p_itfDoHorn
        +p_itfDoStackLight_Blue
        +p_itfDoStackLight_Green
    }

    class FB_BaseExt_Config {
    }

    FB_StackLight_Config --|> FB_BaseExt_Config : extends

    class ITF_StackLight_Config {
        <<interface>>
    }

    FB_StackLight_Config ..|> ITF_StackLight_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_StackLight_Config`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfDoStackLight_Red` |`ITF_DigitalOutput_Config`| `` | Digital outputs |
| `s_itfDoStackLight_Orange` |`ITF_DigitalOutput_Config`| `` |  |
| `s_itfDoStackLight_Blue` |`ITF_DigitalOutput_Config`| `` |  |
| `s_itfDoStackLight_Green` |`ITF_DigitalOutput_Config`| `` |  |
| `s_itfDoStackLight_White` |`ITF_DigitalOutput_Config`| `` |  |
| `s_itfDoHorn` |`ITF_DigitalOutput_Config`| `` |  |
| `s_tmStackLight_FlashTime` |`TIME`| `T#500MS` | Duration of a flash of the stacklights. |


## Properties

<details>
<summary><strong>p_itfDoHorn</strong></summary>

```st
PROPERTY p_itfDoHorn
```

</details>

<details>
<summary><strong>p_itfDoStackLight_Blue</strong></summary>

```st
PROPERTY p_itfDoStackLight_Blue
```

</details>

<details>
<summary><strong>p_itfDoStackLight_Green</strong></summary>

```st
PROPERTY p_itfDoStackLight_Green
```

</details>

<details>
<summary><strong>p_itfDoStackLight_Orange</strong></summary>

```st
PROPERTY p_itfDoStackLight_Orange
```

</details>

<details>
<summary><strong>p_itfDoStackLight_Red</strong></summary>

```st
PROPERTY p_itfDoStackLight_Red
```

</details>

<details>
<summary><strong>p_itfDoStackLight_White</strong></summary>

```st
PROPERTY p_itfDoStackLight_White
```

</details>

<details>
<summary><strong>p_tmStackLight_FlashTime</strong></summary>

```st
PROPERTY p_tmStackLight_FlashTime
```

</details>

