# FB_FlashPulse (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Timers/FB_FlashPulse.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Timers/FB_FlashPulse.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_FlashPulse {
        +i_bEnable: BOOL
        +i_tmON: TIME
        +i_tmOFF: TIME
        +q_bStaActive: BOOL
        +q_bStaActiveOsr: BOOL
        +m_Main()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_FlashPulse --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —
# !

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bEnable` |`BOOL`| `` | Enable |
| `i_tmON` |`TIME`| `` | Time Q = TRUE |
| `i_tmOFF` |`TIME`| `` | Time Q = FALSE |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaActive` |`BOOL`| `` | Output pulse on. |
| `q_bStaActiveOsr` |`BOOL`| `` | One shot rising at pulse on. |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_tonOn` |`TON`| `` |  |
| `s_tonOff` |`TON`| `` |  |


## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

