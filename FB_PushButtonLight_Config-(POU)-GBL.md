
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_PushButtonLight_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/PushButtonLight/_Config/FB_PushButtonLight_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/PushButtonLight/_Config/FB_PushButtonLight_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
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

