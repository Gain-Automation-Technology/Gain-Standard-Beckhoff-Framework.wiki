
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/HMI_CM_MotorDol_AF.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/HMI_CM_MotorDol_AF.TcPOU)

# HMI_CM_MotorDol_AF (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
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

- Extends: [HMI_CM_MotorDol](HMI_CM_MotorDol-%28POU%29-GSBF_HMI)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfCM_MotorDol_AF` | `ITF_CM_MotorDol_AF` |  |
| `s_fbBtnMoveToPos` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | HMI button move to position |
| `s_stHmiParametersAF` | [ST_HMI_CM_MotorDol_AF_Parameters](ST_HMI_CM_MotorDol_AF_Parameters-%28DUT%29-GSBF_HMI) | HMI parameters analog position feedback |
| `s_stHmiValuesAF` | `ST_HMI_CM_motorDol_AF_Values` | HMI values analog position feedback |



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
