
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/HMI_CM_MotorDol_AF.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/HMI_CM_MotorDol_AF.TcPOU)


# HMI_CM_MotorDol_AF (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Internal Variables](#internal-variables)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class HMI_CM_MotorDol_AF {
        +i_itfCM_MotorDol : ITF_CM_MotorDol [HMI_CM_MotorDol]
        +i_bReqEnableHmiControls : BOOL [HMI_CM_Base]
        +p_bEnableHmiControls : BOOL [HMI_CM_Base]
        +m_HmiControl()
        +m_HmiUpdateStates()
        +m_Main() [HMI_CM_Base]
    }

    class HMI_CM_MotorDol {
    }

    HMI_CM_MotorDol_AF --|> HMI_CM_MotorDol : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfCM_MotorDol` | `ITF_CM_MotorDol` | HMI_CM_MotorDol | Upgraded Interface from Control module |
| `i_bReqEnableHmiControls` | `BOOL` | HMI_CM_Base | Enable control by Hmi (Manual mode active) |










## HMI Connections
| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfCM_MotorDol_AF` | `ITF_CM_MotorDol_AF` |  |
| `s_fbBtnMoveToPos` | `FB_HmiButton` | HMI button move to position |
| `s_stHmiParametersAF` | `ST_HMI_CM_MotorDol_AF_Parameters` | HMI parameters analog position feedback |
| `s_stHmiValuesAF` | `ST_HMI_CM_motorDol_AF_Values` | HMI values analog position feedback |

## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bEnableHmiControls` | `BOOL` | HMI_CM_Base | Manual control by hmi is enabled |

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
<details>
<summary><strong>m_Main <em>(inherited from <a href="HMI_CM_Base-%28POU%29-GSBF_HMI">HMI_CM_Base</a>)</em></strong></summary>

Main method of the FB
</details>
