

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL_HMI-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL_HMI Library</a>
	<a href="POUs-GBL_HMI.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL_HMI)</a>
</div>

# FB_HmiButton (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/FB_HmiButton.TcPOU](GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/FB_HmiButton.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Methods](#methods)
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
    }

    class FB_Base {
    }

    FB_HmiButton --|> FB_Base : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_HmiButton | m_Main | Method | Main method of the FB |
| FB_HmiButton | m_Reset | Method | Reset state |
| FB_HmiButton | m_Set | Method | Method to set the state of the button to TRUE, out from the software. |

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bEnable` | `BOOL` | `TRUE` | enable the operation of the button |
| `i_bProcessState` | `BOOL` | `` | Process state of the button	(i.e. feedback contact) |
| `i_bInvisible` | `BOOL` | `FALSE` | make the button invisible on the HMI |
| `i_eCfgButtonType` | [E_Hmi_ButtonType](E_Hmi_ButtonType-%28DUT%29-GBL_HMI) | `E_Hmi_ButtonType.PushButton` | configuration of the button: PUSHBUTTON or TOGGLEBUTTON |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bState` | `BOOL` | `` | The actual status of the button: TRUE = pressed down |
| `q_bStateOsr` | `BOOL` | `` | Rising edge of the button state |
| `q_bStateOsf` | `BOOL` | `` | Falling edge of the button state |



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
