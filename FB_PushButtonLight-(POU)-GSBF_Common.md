
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/FB_PushButtonLight.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/FB_PushButtonLight.TcPOU)


# FB_PushButtonLight (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

This functionblock reads a pushbutton containing a light.
The Function reads the input of the pushbutton. It can also invert and/or add time delays to the digital input.
Additionally, it can turn the light on/off or flash the light (ST_PushButtonLight_Config).

## Class Diagram
```mermaid
classDiagram
    class FB_PushButtonLight {
        +i_bReqLightOn : BOOL
        +i_bReqFlashLight : BOOL
        +i_bReqEnableHmiControls : BOOL [FB_BaseExt]
        +q_bStaInput : BOOL
        +q_bStaInputRaw : BOOL
        +q_bStaInputOsr : BOOL
        +q_bStaInputOsf : BOOL
        +q_bStaInputRawOsr : BOOL
        +q_bStaInputRawOsf : BOOL
        +p_itfConfig : ITF_PushButtonLight_Config
        +p_bEnableHmiControls : BOOL [FB_BaseExt]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_BaseExt {
    }

    FB_PushButtonLight --|> FB_BaseExt : extends

    class ITF_PushButtonLight {
        <<interface>>
    }

    FB_PushButtonLight ..|> ITF_PushButtonLight : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqLightOn` | `BOOL` |  | Request light on |
| `i_bReqFlashLight` | `BOOL` |  | Request to flash light |
| `i_bReqEnableHmiControls` | `BOOL` | FB_BaseExt | Allow manual control from HMI block |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bStaInput` | `BOOL` |  | Filtered value input (can be inverted) |
| `q_bStaInputRaw` | `BOOL` |  | Raw value input (can be inverted), without filtering |
| `q_bStaInputOsr` | `BOOL` |  | one shot rising edge value input |
| `q_bStaInputOsf` | `BOOL` |  | one shot falling edge value input |
| `q_bStaInputRawOsr` | `BOOL` |  | one shot rising edge raw value input, without filtering |
| `q_bStaInputRawOsf` | `BOOL` |  | one shot falling edge raw value input, without filtering |





## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfConfig` | `ITF_PushButtonLight_Config` |  | Gets the interface to the configuration |
| `p_bEnableHmiControls` | `BOOL` | FB_BaseExt |  |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
