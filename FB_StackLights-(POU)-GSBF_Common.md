
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/StackLight/FB_StackLights.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/StackLight/FB_StackLights.TcPOU)


# FB_StackLights (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

This function controls a signal stack of lights with horn.
Available stacklight colors are:
- Red
- Orange/Yellow/Amber
- Blue
- Green
- White

## Class Diagram
```mermaid
classDiagram
    class FB_StackLights {
        +i_bCmdHornOn_Continuous : BOOL
        +i_bCmdHornOn_Flashing : BOOL
        +i_bCmdRedLightOn_Continuous : BOOL
        +i_bCmdOrangeLightOn_Continuous : BOOL
        +i_bCmdBlueLightOn_Continuous : BOOL
        +i_bCmdGreenLightOn_Continuous : BOOL
        +i_bCmdWhiteLightOn_Continuous : BOOL
        +i_bCmdRedLightOn_Flashing : BOOL
        +i_bCmdOrangeLightOn_Flashing : BOOL
        +i_bCmdBlueLightOn_Flashing : BOOL
        +i_bCmdGreenLightOn_Flashing : BOOL
        +i_bCmdWhiteLightOn_Flashing : BOOL
        +i_bReqEnableHmiControls : BOOL [FB_BaseExt]
        +p_itfConfig : ITF_StackLight_Config
        +p_bEnableHmiControls : BOOL [FB_BaseExt]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_BaseExt {
    }

    FB_StackLights --|> FB_BaseExt : extends

    class ITF_StackLights {
        <<interface>>
    }

    FB_StackLights ..|> ITF_StackLights : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bCmdHornOn_Continuous` | `BOOL` |  |  |
| `i_bCmdHornOn_Flashing` | `BOOL` |  |  |
| `i_bCmdRedLightOn_Continuous` | `BOOL` |  |  |
| `i_bCmdOrangeLightOn_Continuous` | `BOOL` |  |  |
| `i_bCmdBlueLightOn_Continuous` | `BOOL` |  |  |
| `i_bCmdGreenLightOn_Continuous` | `BOOL` |  |  |
| `i_bCmdWhiteLightOn_Continuous` | `BOOL` |  |  |
| `i_bCmdRedLightOn_Flashing` | `BOOL` |  |  |
| `i_bCmdOrangeLightOn_Flashing` | `BOOL` |  |  |
| `i_bCmdBlueLightOn_Flashing` | `BOOL` |  |  |
| `i_bCmdGreenLightOn_Flashing` | `BOOL` |  |  |
| `i_bCmdWhiteLightOn_Flashing` | `BOOL` |  |  |
| `i_bReqEnableHmiControls` | `BOOL` | FB_BaseExt | Allow manual control from HMI block |









## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfConfig` | `ITF_StackLight_Config` |  | Gets the interface to the configuration |
| `p_bEnableHmiControls` | `BOOL` | FB_BaseExt |  |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
