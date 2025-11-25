
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU)


# FB_CM_Valve_Config (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CM_Valve_Config {
        +m_Main() : FB_Base
        +p_itfCfgAlmFeedbackBothOn
        +p_itfCfgAlmFeedbackOff
        +p_itfCfgAlmFeedbackOn
        +p_ItfFeedbackOff
        +p_ItfFeedbackOn
        +p_itfVvOff
        +p_itfVvOn
        +p_bCfgBiStable : FB_CM_Valve_Base_Config
        +p_bCfgStateOnError : FB_CM_Valve_Base_Config
        +p_tmCfgBiStableDelay : FB_CM_Valve_Base_Config
        +p_stCfgEventEntry : FB_CM_Base_Config
        +p_sInstancePath : FB_Base
    }

    class FB_CM_Valve_Base_Config {
    }

    FB_CM_Valve_Config --|> FB_CM_Valve_Base_Config : extends

    class ITF_CM_Valve_Config {
        <<interface>>
    }

    FB_CM_Valve_Config ..|> ITF_CM_Valve_Config : implements
```
















## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfCfgAlmFeedbackBothOn` | `` | FB_CM_Valve_Config | Get/Set configuration |
| `p_itfCfgAlmFeedbackOff` | `` | FB_CM_Valve_Config | Get/Set configuration |
| `p_itfCfgAlmFeedbackOn` | `` | FB_CM_Valve_Config | Get/Set configuration |
| `p_ItfFeedbackOff` | `` | FB_CM_Valve_Config | Get/Set configuration |
| `p_ItfFeedbackOn` | `` | FB_CM_Valve_Config | Get/Set configuration |
| `p_itfVvOff` | `` | FB_CM_Valve_Config | Get/Set configuration |
| `p_itfVvOn` | `` | FB_CM_Valve_Config | Get/Set configuration |
| `p_bCfgBiStable` | `BOOL` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_bCfgStateOnError` | `` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_tmCfgBiStableDelay` | `TIME` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_stCfgEventEntry` | `` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | `` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
