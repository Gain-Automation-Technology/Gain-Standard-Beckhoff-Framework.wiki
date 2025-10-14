# FB_HmiLed (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/FB_HmiLed.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/FB_HmiLed.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_HmiLed {
        +i_bEnable: BOOL = TRUE
        +i_bInvisible: BOOL
        +i_eLedColor: E_Hmi_Color
        +m_Main()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_HmiLed --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
### Interfaces/Implements

- Implements: —


## Related Components

This POU uses the following components:- `E_Hmi_Color`- `ST_Hmi_Led`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bEnable` |`BOOL`| `TRUE` | enable the state of the LED	(grayed-out) |
| `i_bInvisible` |`BOOL`| `` | make the led invisible on the HMI. |
| `i_eLedColor` |[E_Hmi_Color](E_Hmi_Color-%28DUT%29-GBL_HMI)| `` | Color to be displayed on the HMI |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_stHmi` |[ST_Hmi_Led](ST_Hmi_Led-%28DUT%29-GBL_HMI)| `` | With HMI |


## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB.

</details>

