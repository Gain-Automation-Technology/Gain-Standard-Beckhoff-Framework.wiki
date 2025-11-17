
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/FB_HmiButton.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/FB_HmiButton.TcPOU)

# FB_HmiButton (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_HmiButton {
        +m_Main()
        +m_Reset()
        +m_Set()
        +i_bEnable : BOOL
        +i_bProcessState : BOOL
        +i_bInvisible : BOOL
        +i_eCfgButtonType : E_Hmi_ButtonType
        +q_bState : BOOL
        +q_bStateOsr : BOOL
        +q_bStateOsf : BOOL
        +s_stHmi : ST_Hmi_Button
        +s_bState : BOOL
        +s_bStateOsr : BOOL
        +s_bStateOsf : BOOL
        +s_bStatePrev : BOOL
        +s_bStaButtonDown : BOOL
        +s_bStaButtonDownOsr : BOOL
        +s_bStaButtonDownOsf : BOOL
        +s_bStaButtonDownPrev : BOOL
        +s_nClickCounter : ULINT
    }

    class FB_Base {
    }

    FB_HmiButton --|> FB_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bEnable | Input | BOOL | FB_HmiButton | enable the operation of the button |
| i_bInvisible | Input | BOOL | FB_HmiButton | make the button invisible on the HMI |
| i_bProcessState | Input | BOOL | FB_HmiButton | Process state of the button	(i.e. feedback contact) |
| [i_eCfgButtonType](E_Hmi_ButtonType-%28DUT%29-GSBF_HMI) | Input | E_Hmi_ButtonType | FB_HmiButton | configuration of the button: PUSHBUTTON or TOGGLEBUTTON |
| m_Main | Method |  | FB_HmiButton | Main method of the FB |
| m_Reset | Method |  | FB_HmiButton | Reset state |
| m_Set | Method |  | FB_HmiButton | Method to set the state of the button to TRUE, out from the software. |
| q_bState | Output | BOOL | FB_HmiButton | The actual status of the button: TRUE = pressed down |
| q_bStateOsf | Output | BOOL | FB_HmiButton | Falling edge of the button state |
| q_bStateOsr | Output | BOOL | FB_HmiButton | Rising edge of the button state |

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bEnable` | `BOOL` | enable the operation of the button |
| `i_bProcessState` | `BOOL` | Process state of the button	(i.e. feedback contact) |
| `i_bInvisible` | `BOOL` | make the button invisible on the HMI |
| `i_eCfgButtonType` | [E_Hmi_ButtonType](E_Hmi_ButtonType-%28DUT%29-GSBF_HMI) | configuration of the button: PUSHBUTTON or TOGGLEBUTTON |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bState` | `BOOL` | The actual status of the button: TRUE = pressed down |
| `q_bStateOsr` | `BOOL` | Rising edge of the button state |
| `q_bStateOsf` | `BOOL` | Falling edge of the button state |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_stHmi` | [ST_Hmi_Button](ST_Hmi_Button-%28DUT%29-GSBF_HMI) | With HMI |
| `s_bState` | `BOOL` |  |
| `s_bStateOsr` | `BOOL` |  |
| `s_bStateOsf` | `BOOL` |  |
| `s_bStatePrev` | `BOOL` |  |
| `s_bStaButtonDown` | `BOOL` |  |
| `s_bStaButtonDownOsr` | `BOOL` |  |
| `s_bStaButtonDownOsf` | `BOOL` |  |
| `s_bStaButtonDownPrev` | `BOOL` |  |
| `s_nClickCounter` | `ULINT` |  |



## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
<details>
<summary><strong>m_Reset</strong></summary>

Reset state
</details>
<details>
<summary><strong>m_Set</strong></summary>

Method to set the state of the button to TRUE, out from the software.
</details>
