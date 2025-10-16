
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_MachineControlsManager_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_MachineControlsManager_Config {
        +m_AddHmi(): BOOL
        +p_aItfDiBtnStart
        +p_aItfDiBtnStop
        +p_itfDoStartButtonLight
    }

    class FB_BaseExt_Config {
    }

    FB_MachineControlsManager_Config --|> FB_BaseExt_Config : extends

    class ITF_MachineControlsManager_Config {
        <<interface>>
    }

    FB_MachineControlsManager_Config ..|> ITF_MachineControlsManager_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_MachineControlsManager_Config`


## Properties

<details>
<summary><strong>p_aItfDiBtnStart</strong></summary>

```st
PROPERTY p_aItfDiBtnStart
```

</details>

<details>
<summary><strong>p_aItfDiBtnStop</strong></summary>

```st
PROPERTY p_aItfDiBtnStop
```

</details>

<details>
<summary><strong>p_itfDoStartButtonLight</strong></summary>

```st
PROPERTY p_itfDoStartButtonLight
```

</details>

<details>
<summary><strong>p_itfDoStopButtonLight</strong></summary>

```st
PROPERTY p_itfDoStopButtonLight
```

</details>

<details>
<summary><strong>p_itfStackLight</strong></summary>

```st
PROPERTY p_itfStackLight
```

</details>

<details>
<summary><strong>p_tmStartButtonLight_FlashTime</strong></summary>

```st
PROPERTY p_tmStartButtonLight_FlashTime
```

</details>

