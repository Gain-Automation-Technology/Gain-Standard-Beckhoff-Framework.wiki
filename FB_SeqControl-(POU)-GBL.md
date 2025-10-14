# FB_SeqControl (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_SeqControl {
        +i_bReqStart: BOOL
        +i_rnActSeqStep: REFERENCE TO INT
        +i_sActSeqStep: STRING
        +q_bStaEntry: BOOL
        +q_bStaExit: BOOL
        +q_tmStepTime: TIME
        +q_astSeqStepHistory: ARRAY[1..c_nSizeOfStepHistory_Index] OF ST_SeqControl_History
        -c_nSizeOfStepHistory_Index: INT
        +m_Main()
        +m_ReqStep()
        +m_AddHmi(): BOOL
        +p_bStaError
        +p_bStaFinished
        +p_bStaIdle
    }

    class FB_Base {
    }

    FB_SeqControl --|> FB_Base : extends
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
| `i_bReqStart` |`BOOL`| `` | Request go to start step at rising edge |
| `i_rnActSeqStep` |`REFERENCE TO INT`| `` |  |
| `i_sActSeqStep` |`STRING`| `` | String value of requested step, only used for stephistory. Use {attribute &#39;to_string&#39;} by ENUM of sequencesteps |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaEntry` |`BOOL`| `` | First PLC cycle of the current step |
| `q_bStaExit` |`BOOL`| `` | Last PLC cycle of the current step |
| `q_tmStepTime` |`TIME`| `` | Duration of the current step |
| `q_astSeqStepHistory` |`ARRAY[1..c_nSizeOfStepHistory_Index] OF ST_SeqControl_History`| `` | Step history; Index 1 is most current step, Index 10 is oldest step. |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nActSeqStep` |`INT`| `` |  |
| `s_nPrevSeqStep` |`INT`| `` |  |
| `s_bReqStart_Done` |`BOOL`| `` |  |
| `s_bStaEntry` |`BOOL`| `` |  |
| `s_sSeqStep` |`STRING`| `` |  |
| `s_tonSeqTimer` |`TON`| `` |  |
| `s_nUpdateStepName` |`INT`| `` |  |
| `c_nSizeOfStepHistory_Index` |`INT`| `10` |  |


## Methods

<details>
<summary><strong>_m_LoggingToLocalArray</strong></summary>

Method that logs the steps with the inputs i_nStep (Step Nr.) and i_sStep (Step Name). 
It also logs how long the step was active.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStep` | `INT` | INPUT |  |
| `i_sStep` | `STRING` | INPUT |  |

</details>

<details>
<summary><strong>_m_LoggingToLogger</strong></summary>

Method that logs the steps with the inputs i_nStep (Step Nr.) and i_sStep (Step Name) to a file. 
It also logs how long the step was active.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStep` | `INT` | INPUT |  |
| `i_nPrevStep` | `INT` | INPUT |  |
| `i_sPrevStep` | `STRING` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB.

</details>

<details>
<summary><strong>m_ReqStep</strong></summary>

Method for changing actual step to requested step.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStep` | `INT` | INPUT |  |

</details>

## Properties

<details>
<summary><strong>p_bStaError</strong></summary>

```st
PROPERTY p_bStaError
```

</details>

<details>
<summary><strong>p_bStaFinished</strong></summary>

```st
PROPERTY p_bStaFinished
```

</details>

<details>
<summary><strong>p_bStaIdle</strong></summary>

```st
PROPERTY p_bStaIdle
```

</details>

