
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/FB_HmiLed.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/FB_HmiLed.TcPOU)


# FB_HmiLed (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Internal Variables](#internal-variables)
- [Methods](#methods)

This FunctionBlock is used to control HMI LEDs.<br>This FB allows to enable the LED, make the LED invisible and determine the color of the LED.

## Class Diagram
```mermaid
classDiagram
    class FB_HmiLed {
        +i_bEnable : BOOL
        +i_bInvisible : BOOL
        +i_bActive : BOOL
        +i_eLedColor : E_Hmi_Color
        +m_Main()
    }

    class FB_Base {
    }

    FB_HmiLed --|> FB_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bEnable` | `BOOL` |  | enable the state of the LED	(grayed-out) |
| `i_bInvisible` | `BOOL` |  | make the led invisible on the HMI |
| `i_bActive` | `BOOL` |  | indicator whether the LED is considered active (true) or non-active (false) |
| `i_eLedColor` | `E_Hmi_Color` |  | Color to be displayed on the HMI |










## HMI Connections
| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_stHmi` | `ST_HmiLed` | With HMI |


## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB.
</details>
