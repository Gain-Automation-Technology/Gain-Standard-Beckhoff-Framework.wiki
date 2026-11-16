
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/StackLight/FB_StackLights.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/StackLight/FB_StackLights.TcPOU)


# FB_StackLights (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

This function controls a signal stack of lights with horn.<br>Available stacklight colors are:<br>- Red<br>- Orange/Yellow/Amber<br>- Blue<br>- Green<br>- White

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
        +p_itfConfig : ITF_StackLight_Config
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
| `i_bCmdHornOn_Continuous` | `BOOL` |  | Command horn on continuous |
| `i_bCmdHornOn_Flashing` | `BOOL` |  | Command horn on flashing |
| `i_bCmdRedLightOn_Continuous` | `BOOL` |  | Command red light on continuous |
| `i_bCmdOrangeLightOn_Continuous` | `BOOL` |  | Command orange light on continuous |
| `i_bCmdBlueLightOn_Continuous` | `BOOL` |  | Command blue light on continuous |
| `i_bCmdGreenLightOn_Continuous` | `BOOL` |  | Command green light on continuous |
| `i_bCmdWhiteLightOn_Continuous` | `BOOL` |  | Command white light on continuous |
| `i_bCmdRedLightOn_Flashing` | `BOOL` |  | Command red light on flashing |
| `i_bCmdOrangeLightOn_Flashing` | `BOOL` |  | Command orange light on flashing |
| `i_bCmdBlueLightOn_Flashing` | `BOOL` |  | Command blue light on flashing |
| `i_bCmdGreenLightOn_Flashing` | `BOOL` |  | Command green light on flashing |
| `i_bCmdWhiteLightOn_Flashing` | `BOOL` |  | Command white light on flashing |











## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfConfig` | `ITF_StackLight_Config` |  | Gets the interface to the configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
