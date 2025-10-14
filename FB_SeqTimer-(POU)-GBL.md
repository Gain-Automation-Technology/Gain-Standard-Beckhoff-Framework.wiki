# FB_SeqTimer (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/FB_SeqTimer.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Sequence/FB_SeqTimer.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_SeqTimer {
        +i_nSeq: INT
        +q_tmStepTime: TIME
        +q_bEntry: BOOL
        +m_Main()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_SeqTimer --|> FB_Base : extends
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
| `i_nSeq` |`INT`| `` | Current Sequencer state |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_tmStepTime` |`TIME`| `` | Step active time |
| `q_bEntry` |`BOOL`| `` | 1st time step active (Entry) |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nOldSeq` |`INT`| `-1` |  |
| `s_tonSeq` |`TON`| `` |  |


## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB.

</details>

