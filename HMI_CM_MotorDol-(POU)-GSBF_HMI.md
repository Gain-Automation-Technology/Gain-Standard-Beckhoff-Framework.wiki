
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU)

# HMI_CM_MotorDol (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class HMI_CM_MotorDol {
        +m_HmiControl()
        +m_HmiUpdateStates()
        +s_itfCM_MotorDol : ITF_CM_MotorDol
        +s_fbBtnStartFwd : FB_HmiButton
        +s_fbBtnStartRev : FB_HmiButton
        +s_fbBtnStop : FB_HmiButton
        +s_fbBtnStatisticsReset : FB_HmiButton
        +s_fbLedRun : FB_HmiLed
    }

    class FB_HMI_Base {
    }

    HMI_CM_MotorDol --|> FB_HMI_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_HmiControl | Method |  | HMI_CM_MotorDol | Hmi control |
| m_HmiUpdateStates | Method |  | HMI_CM_MotorDol | Hmi update states |

## Relationships

### Inheritance/Extension

- Extends: `FB_HMI_Base`



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfCM_MotorDol` | `ITF_CM_MotorDol` | Upgraded Interface from Control module |
| `s_fbBtnStartFwd` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | HMI button to start the motor in forward direction. |
| `s_fbBtnStartRev` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | HMI button to start the motor in reverse direction. |
| `s_fbBtnStop` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | HMI button to stop the motor |
| `s_fbBtnStatisticsReset` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | HMI button to reset all statistic data |
| `s_fbLedRun` | [FB_HmiLed](FB_HmiLed-%28POU%29-GSBF_HMI) | HMI Led run |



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
