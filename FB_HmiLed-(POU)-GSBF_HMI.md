
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/FB_HmiLed.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/FB_HmiLed.TcPOU)

# FB_HmiLed (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_HmiLed {
        +m_Main()
        +i_bEnable : BOOL
        +i_bInvisible : BOOL
        +i_eLedColor : E_Hmi_Color
        +s_stHmi : ST_Hmi_Led
    }

    class FB_Base {
    }

    FB_HmiLed --|> FB_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bEnable | Input | BOOL | FB_HmiLed | enable the state of the LED	(grayed-out) |
| i_bInvisible | Input | BOOL | FB_HmiLed | make the led invisible on the HMI |
| [i_eLedColor](E_Hmi_Color-%28DUT%29-GSBF_HMI) | Input | E_Hmi_Color | FB_HmiLed | Color to be displayed on the HMI |
| m_Main | Method |  | FB_HmiLed | Main method of the FB. |

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bEnable` | `BOOL` | enable the state of the LED	(grayed-out) |
| `i_bInvisible` | `BOOL` | make the led invisible on the HMI |
| `i_eLedColor` | [E_Hmi_Color](E_Hmi_Color-%28DUT%29-GSBF_HMI) | Color to be displayed on the HMI |



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_stHmi` | [ST_Hmi_Led](ST_Hmi_Led-%28DUT%29-GSBF_HMI) | With HMI |



## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB.
</details>
