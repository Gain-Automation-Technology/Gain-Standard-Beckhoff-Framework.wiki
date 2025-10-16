# HMI_CM_Valve (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_Valve/HMI_CM_Valve.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_Valve/HMI_CM_Valve.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class HMI_CM_Valve {
        +m_HmiControl()
        +m_HmiUpdateStates()
        +m_AddHmi(): BOOL
    }

    class FB_HMI_Base {
    }

    HMI_CM_Valve --|> FB_HMI_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: `FB_HMI_Base`
### Interfaces/Implements

- Implements: —


## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfCM_Valve` |`ITF_CM_Valve`| `` | Upgraded Interface from Control module |
| `s_fbBtnOn` |`FB_HmiButton`| `` | HMI button ON |
| `s_fbBtnOff` |`FB_HmiButton`| `` | HMI button OFF |
| `s_fbLedOn` |`FB_HmiLed`| `` | HMI Led ON |
| `s_fbLedOff` |`FB_HmiLed`| `` | HMI Led OFF |


## Methods

<details>
<summary><strong>m_HmiControl</strong></summary>

Hmi control

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bAlwControl` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_HmiUpdateStates</strong></summary>

Hmi update states

</details>

