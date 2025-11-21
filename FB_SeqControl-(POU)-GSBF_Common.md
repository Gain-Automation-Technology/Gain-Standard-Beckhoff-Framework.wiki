
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU)


# FB_SeqControl (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

The FunctionBlock FB_SeqControl is used for controlling sequencers.
As input the FB takes whether to (re)start the sequencer, the actual step and the name of the actual step.
As output the FB gives a BOOL for when a sequencer is entering a step, exiting a step and a TIME with the time the step was active.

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
    }

    class FB_Base {
    }

    FB_SeqControl --|> FB_Base : extends

    class ITF_FB_SeqControl {
        <<interface>>
    }

    FB_SeqControl ..|> ITF_FB_SeqControl : implements
```

















## Inputs
| Method | Name | Type | Description |
| ------ | ---- | ---- | ----------- |
| `m_getResult` | `i_sActSeqStep` | `STRING` |  |
| `m_getResult` | `i_bDisableLogger` | `BOOL` |  |
| `m_ReqStep` | `i_nStep` | `INT` |  |
| `m_SubSeq` | `i_itfSubSequencer` | `ITF_FB_SeqControl` |  |
| `m_SubSeq` | `i_nOnReady` | `INT` |  |
| `m_SubSeq` | `i_nOnError` | `INT` |  |
| `m_SubSeq` | `i_nOnTimeOut` | `INT` |  |
| `m_SubSeq` | `i_tmTimeOut` | `TIME` |  |
| `m_SubSeqOnError` | `i_itfSubSequencer` | `ITF_FB_SeqControl` |  |
| `m_SubSeqOnError` | `i_nOnError` | `INT` |  |
| `m_SubSeqOnReady` | `i_itfSubSequencer` | `ITF_FB_SeqControl` |  |
| `m_SubSeqOnReady` | `i_nOnReady` | `INT` |  |
| `m_Update` | `i_sActSeqStep` | `STRING` |  |
| `m_Update` | `i_bDisableLogger` | `BOOL` |  |



## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaEntry` | `BOOL` | FB_SeqControl | Entry of step is active, First pc scan a sequencer step is called |
| `p_bStaError` | `BOOL` | FB_SeqControl | Error step is active |
| `p_bStaIdle` | `BOOL` | FB_SeqControl | Idle step is active |
| `p_bStaReady` | `BOOL` | FB_SeqControl | Ready step is active |
| `p_nActStep` | `INT` | FB_SeqControl | Active step number |
| `p_rstaHistory` | `REFERENCE TO ARRAY[1..10] OF T_MaxString` | FB_SeqControl | History information of the last 10 steps |
| `p_sActStep` | `T_MaxString` | FB_SeqControl | Active step name |
| `p_tmStepTime` | `TIME` | FB_SeqControl | Active step time |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_getResult</strong> → <a href="ITF_FB_SeqControl-%28ITF%29-GSBF_Common">ITF_FB_SeqControl</a></summary>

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
| `i_nOnTimeOut` | `INT` | INPUT |  |
| `i_tmTimeOut` | `TIME` | INPUT |  |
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
