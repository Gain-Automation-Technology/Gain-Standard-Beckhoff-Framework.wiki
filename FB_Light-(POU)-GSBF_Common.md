
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU)


# FB_Light (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

This functionblock controls a light.
The Function enables the user to turn a light on or off. It also enables to flash the light with the help of ST_Light_Config. 
The time the light is on and/or off can be set for each.

## Class Diagram
```mermaid
classDiagram
    class FB_Light {
        +i_bReqLightOn : BOOL
        +i_bReqFlashLight : BOOL
        +i_bReqEnableHmiControls : BOOL [FB_BaseExt]
        +q_bStaLightOn : BOOL
        +p_itfConfig : ITF_Light_Config
        +p_bEnableHmiControls : BOOL [FB_BaseExt]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_BaseExt {
    }

    FB_Light --|> FB_BaseExt : extends

    class ITF_Light {
        <<interface>>
    }

    FB_Light ..|> ITF_Light : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqLightOn` | `BOOL` |  | Request light on |
| `i_bReqFlashLight` | `BOOL` |  | Request light on (flashing) |
| `i_bReqEnableHmiControls` | `BOOL` | FB_BaseExt | Allow manual control from HMI block |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bStaLightOn` | `BOOL` |  | Status of the Light in button |





## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfConfig` | `ITF_Light_Config` |  | Gets the interface to the configuration |
| `p_bEnableHmiControls` | `BOOL` | FB_BaseExt |  |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
