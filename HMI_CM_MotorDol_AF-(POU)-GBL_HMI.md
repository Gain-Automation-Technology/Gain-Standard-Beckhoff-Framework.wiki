# HMI_CM_MotorDol_AF (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/HMI_CM_MotorDol_AF.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/HMI_CM_MotorDol_AF.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class HMI_CM_MotorDol_AF {
        +m_HmiControl()
        +m_HmiUpdateStates()
        +m_AddHmi(): BOOL
    }

    class HMI_CM_MotorDol {
    }

    HMI_CM_MotorDol_AF --|> HMI_CM_MotorDol : extends
```

## Relationships

### Inheritance/Extension

- Extends: [HMI_CM_MotorDol](HMI_CM_MotorDol-%28POU%29-GBL_HMI)
### Interfaces/Implements

- Implements: —


## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfCM_MotorDol_AF` |`ITF_CM_MotorDol_AF`| `` |  |
| `s_fbBtnMoveToPos` |`FB_HmiButton`| `` | HMI button move to position |
| `s_stHmiParametersAF` |[ST_HMI_CM_MotorDol_AF_Parameters](ST_HMI_CM_MotorDol_AF_Parameters-%28DUT%29-GBL_HMI)| `` | HMI parameters analog position feedback |
| `s_stHmiValuesAF` |`ST_HMI_CM_motorDol_AF_Values`| `` | HMI values analog position feedback |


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

