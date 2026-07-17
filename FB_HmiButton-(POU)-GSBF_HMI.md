
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/FB_HmiButton.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/FB_HmiButton.TcPOU)


# FB_HmiButton (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Internal Variables](#internal-variables)
- [Methods](#methods)

This FunctionBlock is used to control HMI Buttons.<br>This FB allows to enable the Button, monitor the process state of the button, make the Button invisible and determine the button type. <br>As output, the FB gives the status of the button, as well as the rising and falling edge of the button state.

## Class Diagram
```mermaid
classDiagram
    class FB_HmiButton {
        +i_bEnable : BOOL
        +i_bProcessState : BOOL
        +i_bInvisible : BOOL
        +i_eCfgButtonType : E_HmiButtonType
        +q_bState : BOOL
        +q_bStateOsr : BOOL
        +q_bStateOsf : BOOL
        +m_Main()
        +m_Reset()
        +m_Set()
    }

    class FB_Base {
    }

    FB_HmiButton --|> FB_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bEnable` | `BOOL` |  | enable the operation of the button |
| `i_bProcessState` | `BOOL` |  | Process state of the button	(i.e. feedback contact) |
| `i_bInvisible` | `BOOL` |  | make the button invisible on the HMI |
| `i_eCfgButtonType` | `E_HmiButtonType` |  | configuration of the button: PUSHBUTTON or TOGGLEBUTTON |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bState` | `BOOL` |  | The actual status of the button: TRUE = pressed down |
| `q_bStateOsr` | `BOOL` |  | Rising edge of the button state |
| `q_bStateOsf` | `BOOL` |  | Falling edge of the button state |






## HMI Connections
| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_stHmi` | `ST_HmiButton` | With HMI |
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

Allow the PLC to reset the push button (set state to false).
</details>
<details>
<summary><strong>m_Set</strong></summary>

Allow the PLC to set the push button (set state to true).
</details>
