# FB_SeqControl (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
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
        -c_nSizeOfStepHistory_Index: INT
        +m_getResult() ITF_FB_SeqControl
        +m_Main()
        +m_ReqStep()
        +m_Update()
        +m_AddHmi(): BOOL
        +p_bStaEntry
        +p_bStaError
        +p_bStaReady
    }

    class FB_Base {
    }

    FB_SeqControl --|> FB_Base : extends

    class ITF_FB_SeqControl {
        <<interface>>
    }

    FB_SeqControl ..|> ITF_FB_SeqControl : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_FB_SeqControl`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqStart` |`BOOL`| `` | Request go to start step at rising edge |
| `i_rnActSeqStep` |`REFERENCE TO INT`| `` |  |
| `i_sActSeqStep` |`STRING`| `` | String value of requested step, only used for stephistory. Use {attribute &#39;to_string&#39;} by ENUM of sequencesteps |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nPrevSeqStep` |`INT`| `` |  |
| `s_bReqStart_Done` |`BOOL`| `` |  |
| `s_bStaEntry` |`BOOL`| `` |  |
| `s_sActLogStep` |`T_MaxString`| `` |  |
| `s_sPrevLogStep` |`T_MaxString`| `` |  |
| `s_nPrevLogStep` |`INT`| `` |  |
| `s_tmPrevLogStepTime` |`TIME`| `` |  |
| `s_nActLogStep` |`INT`| `` |  |
| `s_bForceLogging` |`BOOL`| `` |  |
| `s_bRestart` |`BOOL`| `` |  |
| `s_tonSeqTimer` |`TON`| `` |  |
| `s_asSeqStepHistory` |`ARRAY[1..c_nSizeOfStepHistory_Index] OF T_MaxString`| `` | Step history; Index 1 is most current step, Index 10 is oldest step. |
| `c_nSizeOfStepHistory_Index` |`INT`| `10` |  |


## Methods

<details>
<summary><strong>_m_LoggingToLocalArray</strong></summary>

Method that logs the steps with the inputs i_nStep (Step Nr.) and i_sStep (Step Name). 
It also logs how long the step was active.

</details>

<details>
<summary><strong>_m_LoggingToLogger</strong></summary>

Method that logs the steps with the inputs i_nStep (Step Nr.) and i_sStep (Step Name) to a file. 
It also logs how long the step was active.

</details>

<details>
<summary><strong>m_getResult</strong> → ITF_FB_SeqControl</summary>

Update the sequencer and get an interface to the sequencer
Call this method after te CASE structure
The interface can be uses as result of a procedure call

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sActSeqStep` | `STRING` | INPUT |  |
| `i_bDisableLogger` | `BOOL` | INPUT |  |

#### Returns
**ITF_FB_SeqControl**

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

<details>
<summary><strong>m_Update</strong></summary>

Update the logger
Call this method after te CASE structure

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sActSeqStep` | `STRING` | INPUT |  |
| `i_bDisableLogger` | `BOOL` | INPUT |  |

</details>

## Properties

<details>
<summary><strong>p_bStaEntry</strong></summary>

```st
PROPERTY p_bStaEntry
```

</details>

<details>
<summary><strong>p_bStaError</strong></summary>

```st
PROPERTY p_bStaError
```

</details>

<details>
<summary><strong>p_bStaReady</strong></summary>

```st
PROPERTY p_bStaReady
```

</details>

<details>
<summary><strong>p_nActStep</strong></summary>

```st
PROPERTY p_nActStep
```

</details>

<details>
<summary><strong>p_rstaHistory</strong></summary>

```st
PROPERTY p_rstaHistory
```

</details>

<details>
<summary><strong>p_sActStep</strong></summary>

```st
PROPERTY p_sActStep
```

</details>

<details>
<summary><strong>p_tmStepTime</strong></summary>

```st
PROPERTY p_tmStepTime
```

</details>

