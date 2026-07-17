
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Valve/HMI_CM_Valve.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Valve/HMI_CM_Valve.TcPOU)


# HMI_CM_Valve (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Internal Variables](#internal-variables)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class HMI_CM_Valve {
        +i_itfCM_Valve : ITF_CM_Valve
        +i_bReqEnableHmiControls : BOOL [HMI_CM_Base]
        +p_bEnableHmiControls : BOOL [HMI_CM_Base]
        +m_Main() [HMI_CM_Base]
    }

    class HMI_CM_Base {
    }

    HMI_CM_Valve --|> HMI_CM_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfCM_Valve` | `ITF_CM_Valve` |  | Upgraded Interface from Control module |
| `i_bReqEnableHmiControls` | `BOOL` | HMI_CM_Base | Enable control by Hmi (Manual mode active) |










## HMI Connections
| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_stHmiValues` | `ST_HMI_CM_Valve_Values` | Hmi objects |
| `s_fbBtnOn` | `FB_HmiButton` | HMI button ON |
| `s_fbBtnOff` | `FB_HmiButton` | HMI button OFF |
| `s_fbLedOn` | `FB_HmiLed` | HMI Led ON |
| `s_fbLedOff` | `FB_HmiLed` | HMI Led OFF |

## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bEnableHmiControls` | `BOOL` | HMI_CM_Base | Manual control by hmi is enabled |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="HMI_CM_Base-%28POU%29-GSBF_HMI">HMI_CM_Base</a>)</em></strong></summary>

Main method of the FB
</details>
