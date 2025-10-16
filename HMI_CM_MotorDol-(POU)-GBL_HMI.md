# HMI_CM_MotorDol (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class HMI_CM_MotorDol {
        +m_HmiControl()
        +m_HmiUpdateStates()
        +m_AddHmi(): BOOL
    }

    class FB_HMI_Base {
    }

    HMI_CM_MotorDol --|> FB_HMI_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: `FB_HMI_Base`
### Interfaces/Implements

- Implements: —


## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfCM_MotorDol` |`ITF_CM_MotorDol`| `` | Upgraded Interface from Control module |
| `s_fbBtnStartFwd` |`FB_HmiButton`| `` | HMI button to start the motor in forward direction. |
| `s_fbBtnStartRev` |`FB_HmiButton`| `` | HMI button to start the motor in reverse direction. |
| `s_fbBtnStop` |`FB_HmiButton`| `` | HMI button to stop the motor |
| `s_fbBtnStatisticsReset` |`FB_HmiButton`| `` | HMI button to reset all statistic data |
| `s_fbLedRun` |`FB_HmiLed`| `` | HMI Led run |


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

