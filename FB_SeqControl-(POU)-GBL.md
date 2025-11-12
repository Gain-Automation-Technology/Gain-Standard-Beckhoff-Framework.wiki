
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU)

# FB_SeqControl (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_SeqControl {
        +m_getResult()
        +m_Main()
        +m_ReqStep()
        +m_SubSeq()
        +m_SubSeqOnError()
        +m_SubSeqOnReady()
        +m_Update()
        +p_bStaEntry
        +p_bStaError
        +p_bStaIdle
        +p_bStaReady
        +p_nActStep
        +p_rstaHistory
        +p_sActStep
        +p_tmStepTime
        +p_sInstancePath : FB_Base
        +i_bReqStart : BOOL
        +i_rnActSeqStep : REFERENCE TO INT
        +i_sActSeqStep : STRING
        +s_nPrevSeqStep : INT
        +s_bReqStart_Done : BOOL
        +s_bStaEntry : BOOL
        +s_sActLogStep : T_MaxString
        +s_sPrevLogStep : T_MaxString
        +s_nPrevLogStep : INT
        +s_tmPrevLogStepTime : TIME
        +s_nActLogStep : INT
        +s_bForceLogging : BOOL
        +s_bRestart : BOOL
        +s_tonSeqTimer : TON
        +s_asSeqStepHistory : ARRAY[1..c_nSizeOfStepHistory_Index] OF T_MaxString
    }

    class FB_Base {
    }

    FB_SeqControl --|> FB_Base : extends

    class ITF_FB_SeqControl {
        <<interface>>
    }

    FB_SeqControl ..|> ITF_FB_SeqControl : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bReqStart | Input | BOOL | FB_SeqControl | Request go to start step at rising edge |
| i_rnActSeqStep | Input | REFERENCE TO INT | FB_SeqControl |  |
| i_sActSeqStep | Input | STRING | FB_SeqControl | String value of requested step, only used for stephistory. Use {attribute 'to_string'} by ENUM of sequencesteps |
| m_Main | Method |  | FB_SeqControl | Main method of the FB. |
| m_ReqStep | Method |  | FB_SeqControl | Method for changing actual step to requested step. |
| m_SubSeq | Method |  | FB_SeqControl | Method for calling another method with a sequencer. Methode has to give back ITF_FB_SeqControl |
| m_SubSeqOnError | Method |  | FB_SeqControl | Method for calling another method with a sequencer. Methode has to give back ITF_FB_SeqControl |
| m_SubSeqOnReady | Method |  | FB_SeqControl | Method for calling another method with a sequencer. Methode has to give back ITF_FB_SeqControl |
| m_Update | Method |  | FB_SeqControl | Update the logger Call this method after te CASE structure |
| [m_getResult](ITF_FB_SeqControl-%28ITF%29-GBL) | Method | ITF_FB_SeqControl | FB_SeqControl | Update the sequencer and get an interface to the sequencer Call this method after te CASE structure The interface can be uses as result of a procedure call |
| p_bStaEntry | Property | BOOL | FB_SeqControl | Entry of step is active, First pc scan a sequencer step is called |
| p_bStaError | Property | BOOL | FB_SeqControl | Error step is active |
| p_bStaIdle | Property | BOOL | FB_SeqControl | Idle step is active |
| p_bStaReady | Property | BOOL | FB_SeqControl | Ready step is active |
| p_nActStep | Property | INT | FB_SeqControl | Active step number |
| p_rstaHistory | Property | REFERENCE TO ARRAY[1..10] OF T_MaxString | FB_SeqControl | History information of the last 10 steps |
| p_sActStep | Property | T_MaxString | FB_SeqControl | Active step name |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |
| p_tmStepTime | Property | TIME | FB_SeqControl | Active step time |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqStart` | `BOOL` | `` | Request go to start step at rising edge |
| `i_rnActSeqStep` | `REFERENCE TO INT` | `` |  |
| `i_sActSeqStep` | `STRING` | `` | String value of requested step, only used for stephistory. Use {attribute 'to_string'} by ENUM of sequencesteps |




## Methods

<details>
<summary><strong>m_getResult</strong> → <a href="ITF_FB_SeqControl-%28ITF%29-GBL">ITF_FB_SeqControl</a></summary>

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
<summary><strong>m_SubSeq</strong></summary>

Method for calling another method with a sequencer. Methode has to give back ITF_FB_SeqControl
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfSubSequencer` | `ITF_FB_SeqControl` | INPUT |  |
| `i_nOnReady` | `INT` | INPUT |  |
| `i_nOnError` | `INT` | INPUT |  |
</details>
<details>
<summary><strong>m_SubSeqOnError</strong></summary>

Method for calling another method with a sequencer. Methode has to give back ITF_FB_SeqControl
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfSubSequencer` | `ITF_FB_SeqControl` | INPUT |  |
| `i_nOnError` | `INT` | INPUT |  |
</details>
<details>
<summary><strong>m_SubSeqOnReady</strong></summary>

Method for calling another method with a sequencer. Methode has to give back ITF_FB_SeqControl
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfSubSequencer` | `ITF_FB_SeqControl` | INPUT |  |
| `i_nOnReady` | `INT` | INPUT |  |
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
