# FB_MachineControlsManager_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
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

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_aItfDiBtnStart` |`ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config`| `` | Digital inputs |
| `s_aItfDiBtnStop` |`ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config`| `` |  |
| `s_itfDoStartButtonLight` |`ITF_DigitalOutput_Config`| `` | Digital outputs |
| `s_itfDoStopButtonLight` |`ITF_DigitalOutput_Config`| `` |  |
| `s_tmStartButtonLight_FlashTime` |`TIME`| `T#500MS` | Duration of a flash of the start button light. |
| `s_itfStackLight` |`ITF_StackLight_Config`| `` | Configuration of the stacklight |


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

