# FB_TON_Retentive (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Timers/FB_TON_Retentive.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Timers/FB_TON_Retentive.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_TON_Retentive {
        +i_bIN: BOOL
        +i_bReset: BOOL
        +i_tmPT: TIME
        +q_bQ: BOOL
        +q_tmET: TIME
        +m_Main()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_TON_Retentive --|> FB_Base : extends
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
| `i_bIN` |`BOOL`| `` | Start Timer |
| `i_bReset` |`BOOL`| `` | Reset Timer |
| `i_tmPT` |`TIME`| `` | Total delay Time |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bQ` |`BOOL`| `` | Output |
| `q_tmET` |`TIME`| `` | Time count |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbGetCurTaskIdx` |`GETCURTASKINDEX`| `` |  |
| `s_tmCycletime` |`TIME`| `` |  |


## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

