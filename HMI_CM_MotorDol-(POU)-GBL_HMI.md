
<div style="margin-bottom: 12px;">
	<a href="GBL_HMI-library" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU)

# HMI_CM_MotorDol (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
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
