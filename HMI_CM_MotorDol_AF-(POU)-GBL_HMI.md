
<div style="margin-bottom: 12px;">
	<a href="GBL_HMI-library" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/HMI_CM_MotorDol_AF.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/HMI_CM_MotorDol_AF.TcPOU)

# HMI_CM_MotorDol_AF (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class HMI_CM_MotorDol_AF {
        +m_HmiControl()
        +m_HmiUpdateStates()
        +s_itfCM_MotorDol_AF : ITF_CM_MotorDol_AF
        +s_fbBtnMoveToPos : FB_HmiButton
        +s_stHmiParametersAF : ST_HMI_CM_MotorDol_AF_Parameters
        +s_stHmiValuesAF : ST_HMI_CM_motorDol_AF_Values
    }

    class HMI_CM_MotorDol {
    }

    HMI_CM_MotorDol_AF --|> HMI_CM_MotorDol : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_HmiControl | Method |  | HMI_CM_MotorDol_AF | Hmi control |
| m_HmiUpdateStates | Method |  | HMI_CM_MotorDol_AF | Hmi update states |

## Relationships

### Inheritance/Extension

- Extends: [HMI_CM_MotorDol](HMI_CM_MotorDol-%28POU%29-GBL_HMI)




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
