# FB_HmiButton (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/FB_HmiButton.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/FB_HmiButton.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_HmiButton {
        +i_bEnable: BOOL = TRUE
        +i_bProcessState: BOOL
        +i_bInvisible: BOOL = FALSE
        +i_eCfgButtonType: E_Hmi_ButtonType = E_Hmi_ButtonType.PushButton
        +q_bState: BOOL
        +q_bStateOsr: BOOL
        +q_bStateOsf: BOOL
        +m_Main()
        +m_Reset()
        +m_Set()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_HmiButton --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
### Interfaces/Implements

- Implements: —


## Related Components

This POU uses the following components:- `E_Hmi_ButtonType`- `ST_Hmi_Button`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bEnable` |`BOOL`| `TRUE` | enable the operation of the button |
| `i_bProcessState` |`BOOL`| `` | Process state of the button	(i.e. feedback contact) |
| `i_bInvisible` |`BOOL`| `FALSE` | make the button invisible on the HMI |
| `i_eCfgButtonType` |[E_Hmi_ButtonType](E_Hmi_ButtonType-%28DUT%29-GBL_HMI)| `E_Hmi_ButtonType.PushButton` | configuration of the button: PUSHBUTTON or TOGGLEBUTTON |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bState` |`BOOL`| `` | The actual status of the button: TRUE = pressed down |
| `q_bStateOsr` |`BOOL`| `` | Rising edge of the button state |
| `q_bStateOsf` |`BOOL`| `` | Falling edge of the button state |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_stHmi` |[ST_Hmi_Button](ST_Hmi_Button-%28DUT%29-GBL_HMI)| `` | With HMI |
| `s_bState` |`BOOL`| `` |  |
| `s_bStateOsr` |`BOOL`| `` |  |
| `s_bStateOsf` |`BOOL`| `` |  |
| `s_bStatePrev` |`BOOL`| `` |  |
| `s_bStaButtonDown` |`BOOL`| `` |  |
| `s_bStaButtonDownOsr` |`BOOL`| `` |  |
| `s_bStaButtonDownOsf` |`BOOL`| `` |  |
| `s_bStaButtonDownPrev` |`BOOL`| `` |  |
| `s_nClickCounter` |`ULINT`| `` |  |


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

