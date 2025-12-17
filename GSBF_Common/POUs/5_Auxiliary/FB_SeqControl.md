
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU)


# FB_SeqControl (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

The FunctionBlock FB_SeqControl is used for controlling sequencers.
As input the FB takes whether to (re)start the sequencer, the actual step and the name of the actual step.
As output the FB gives a BOOL for when a sequencer is entering a step, exiting a step and a TIME with the time the step was active.

## Class Diagram
```mermaid
classDiagram
    class FB_SeqControl {
        +i_bReqStart : BOOL
        +i_rnActSeqStep : REFERENCE TO INT
        +i_sActSeqStep : STRING
        +p_bStaEntry : BOOL
        +p_bStaError : BOOL
        +p_bStaIdle : BOOL
        +p_bStaReady : BOOL
        +p_nActStep : INT
        +p_rstaHistory : REFERENCE TO ARRAY[1..10] OF T_MaxString
        +p_sActStep : T_MaxString
        +p_tmStepTime : TIME
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_getResult() : ITF_FB_SeqControl
        +m_Main()
        +m_ReqStep()
        +m_SubSeq()
        +m_SubSeqOnError()
        +m_SubSeqOnReady()
        +m_Update()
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
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqStart` | `BOOL` |  | Request go to start step at rising edge |
| `i_rnActSeqStep` | `REFERENCE TO INT` |  |  |
| `i_sActSeqStep` | `STRING` |  | String value of requested step, only used for stephistory. Use {attribute 'to_string'} by ENUM of sequencesteps |









## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaEntry` | `BOOL` |  | Entry of step is active, First pc scan a sequencer step is called |
| `p_bStaError` | `BOOL` |  | Error step is active |
| `p_bStaIdle` | `BOOL` |  | Idle step is active |
| `p_bStaReady` | `BOOL` |  | Ready step is active |
| `p_nActStep` | `INT` |  | Active step number |
| `p_rstaHistory` | `REFERENCE TO ARRAY[1..10] OF T_MaxString` |  | History information of the last 10 steps |
| `p_sActStep` | `T_MaxString` |  | Active step name |
| `p_tmStepTime` | `TIME` |  | Active step time |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_getResult</strong> → <a href="GSBF_Common/POUs/5_Auxiliary/Sequence/_DUTs/ITF_FB_SeqControl">ITF_FB_SeqControl</a></summary>

Update the sequencer and get an interface to the sequencer
Call this method after te CASE structure
The interface can be uses as result of a procedure call
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sActSeqStep` | `STRING` | INPUT | String value of requested step, only used for stephistory. Use {attribute 'to_string'} by ENUM of sequencesteps |
| `i_bDisableLogger` | `BOOL` | INPUT | Disable logging to global logger |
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
| `i_sActSeqStep` | `STRING` | INPUT | String value of requested step, only used for stephistory. Use {attribute 'to_string'} by ENUM of sequencesteps |
| `i_bDisableLogger` | `BOOL` | INPUT | Disable logging to global logger |
</details>
