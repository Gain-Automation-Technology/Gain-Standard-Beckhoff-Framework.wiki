
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_Valve_Hardware (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Hardware/FB_CM_Valve_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Hardware/FB_CM_Valve_Hardware.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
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

