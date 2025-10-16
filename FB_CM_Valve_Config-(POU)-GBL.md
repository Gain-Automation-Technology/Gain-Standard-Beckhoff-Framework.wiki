
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_Valve_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Valve_Config {
        +m_AddHmi(): BOOL
        +p_itfCfgAlmFeedbackBothOn
        +p_itfCfgAlmFeedbackOff
        +p_itfCfgAlmFeedbackOn
    }

    class FB_CM_Valve_Base_Config {
    }

    FB_CM_Valve_Config --|> FB_CM_Valve_Base_Config : extends

    class ITF_CM_Valve_Config {
        <<interface>>
    }

    FB_CM_Valve_Config ..|> ITF_CM_Valve_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Valve_Config`


## Properties

<details>
<summary><strong>p_itfCfgAlmFeedbackBothOn</strong></summary>

```st
PROPERTY p_itfCfgAlmFeedbackBothOn
```

</details>

<details>
<summary><strong>p_itfCfgAlmFeedbackOff</strong></summary>

```st
PROPERTY p_itfCfgAlmFeedbackOff
```

</details>

<details>
<summary><strong>p_itfCfgAlmFeedbackOn</strong></summary>

```st
PROPERTY p_itfCfgAlmFeedbackOn
```

</details>

<details>
<summary><strong>p_ItfFeedbackOff</strong></summary>

```st
PROPERTY p_ItfFeedbackOff
```

</details>

<details>
<summary><strong>p_ItfFeedbackOn</strong></summary>

```st
PROPERTY p_ItfFeedbackOn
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

