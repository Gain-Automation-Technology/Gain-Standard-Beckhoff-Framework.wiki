
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU)


# HMI_CM_MotorDol (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Internal Variables](#internal-variables)
- [Properties](#properties)
- [Methods](#methods)

This function is used to send HMI requests from the HMI to CM_MotorDol (located in GBL)

## Class Diagram
```mermaid
classDiagram
    class HMI_CM_MotorDol {
        +i_itfCM_MotorDol : ITF_CM_MotorDol
        +i_bReqEnableHmiControls : BOOL [HMI_CM_Base]
        +p_bEnableHmiControls : BOOL [HMI_CM_Base]
        +m_Main() [HMI_CM_Base]
    }

    class HMI_CM_Base {
    }

    HMI_CM_MotorDol --|> HMI_CM_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfCM_MotorDol` | `ITF_CM_MotorDol` |  | Upgraded Interface from Control module |
| `i_bReqEnableHmiControls` | `BOOL` | HMI_CM_Base | Enable control by Hmi (Manual mode active) |










## HMI Connections
| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fbBtnStartFwd` | `FB_HmiButton` | HMI button to start the motor in forward direction. |
| `s_fbBtnStartRev` | `FB_HmiButton` | HMI button to start the motor in reverse direction. |
| `s_fbBtnStop` | `FB_HmiButton` | HMI button to stop the motor |
| `s_fbBtnStatisticsReset` | `FB_HmiButton` | HMI button to reset all statistic data |
| `s_fbLedRun` | `FB_HmiLed` | HMI Led run |

## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bEnableHmiControls` | `BOOL` | HMI_CM_Base | Manual control by hmi is enabled |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="HMI_CM_Base-%28POU%29-GSBF_HMI">HMI_CM_Base</a>)</em></strong></summary>

Main method of the FB
</details>
