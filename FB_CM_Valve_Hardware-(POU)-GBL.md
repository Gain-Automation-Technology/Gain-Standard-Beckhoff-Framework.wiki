# FB_CM_Valve_Hardware (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Hardware/FB_CM_Valve_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Hardware/FB_CM_Valve_Hardware.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Valve_Hardware {
        +m_AddHmi(): BOOL
        +p_ItfFbOff
        +p_ItfFbOn
        +p_itfVvOff
    }

    class FB_Base {
    }

    FB_CM_Valve_Hardware --|> FB_Base : extends

    class ITF_CM_Valve_Hardware {
        <<interface>>
    }

    FB_CM_Valve_Hardware ..|> ITF_CM_Valve_Hardware : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Valve_Hardware`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbFbOn` |`FB_DigitalInput`| `` |  |
| `s_fbFbOff` |`FB_DigitalInput`| `` |  |
| `s_fbVvOn` |`FB_DigitalOutput`| `` |  |
| `s_fbVvOff` |`FB_DigitalOutput`| `` |  |


## Properties

<details>
<summary><strong>p_ItfFbOff</strong></summary>

```st
PROPERTY p_ItfFbOff
```

</details>

<details>
<summary><strong>p_ItfFbOn</strong></summary>

```st
PROPERTY p_ItfFbOn
```

</details>

<details>
<summary><strong>p_itfVvOff</strong></summary>

```st
PROPERTY p_itfVvOff
```

</details>

<details>
<summary><strong>p_itfVvOn</strong></summary>

```st
PROPERTY p_itfVvOn
```

</details>

