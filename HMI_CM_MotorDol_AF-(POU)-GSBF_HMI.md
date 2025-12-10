
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/HMI_CM_MotorDol_AF.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/HMI_CM_MotorDol_AF.TcPOU)


# HMI_CM_MotorDol_AF (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class HMI_CM_MotorDol_AF {
        +i_itfCM_MotorDol : ITF_CM_MotorDol [HMI_CM_MotorDol]
        +m_HmiControl()
        +m_HmiUpdateStates()
    }

    class HMI_CM_MotorDol {
    }

    HMI_CM_MotorDol_AF --|> HMI_CM_MotorDol : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfCM_MotorDol` | `ITF_CM_MotorDol` | HMI_CM_MotorDol | Upgraded Interface from Control module |










## Methods
<details>
<summary><strong>m_HmiControl</strong></summary>

Auto-generated description for HmiControl.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bAlwControl` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_HmiUpdateStates</strong></summary>

Auto-generated description for HmiUpdateStates.
</details>
