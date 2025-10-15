# FB_AlarmHandler_HmiGain (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler_HmiGain.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler_HmiGain.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_AlarmHandler_HmiGain {
        +i_itfAlarmHandler: ITF_AlarmHandler
        +i_nCfgLocation: INT = 0
        +m_Main()
        +m_ResetState()
        +m_SetState()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_AlarmHandler_HmiGain --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
### Interfaces/Implements

- Implements: —


## 🔗 Related Components

This component uses the following components:

- `ITF_AlarmHandler`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_itfAlarmHandler` |`ITF_AlarmHandler`| `` |  |
| `i_nCfgLocation` |`INT`| `0` | Location / area of alarm; delault 0 |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bAlmActiveOld` |`BOOL`| `` |  |
| `s_bConfigOk` |`BOOL`| `` | Configuration |
| `s_nWordNo` |`INT`| `` |  |
| `s_nBitNo` |`INT`| `` |  |


## Methods

<details>
<summary><strong>_m_Init</strong></summary>

Initialize component

</details>

<details>
<summary><strong>_m_SetAlarmConfig</strong></summary>

Set alarm config

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method implementation

</details>

<details>
<summary><strong>m_ResetState</strong></summary>

Reset state

</details>

<details>
<summary><strong>m_SetState</strong></summary>

Set state

</details>

