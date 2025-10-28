

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_SeqControl (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU](GBL/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU)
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
        +m_Update()
        +p_bStaEntry
        +p_bStaError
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


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_SeqControl | m_getResult | Method | Update the sequencer and get an interface to the sequencer Call this method after te CASE structure The interface can be uses as result of a procedure call |
| FB_SeqControl | m_Main | Method | Main method of the FB. |
| FB_SeqControl | m_ReqStep | Method | Method for changing actual step to requested step. |
| FB_SeqControl | m_Update | Method | Update the logger Call this method after te CASE structure |
| FB_SeqControl | p_bStaEntry | Property |  |
| FB_SeqControl | p_bStaError | Property |  |
| FB_SeqControl | p_bStaReady | Property |  |
| FB_SeqControl | p_nActStep | Property |  |
| FB_SeqControl | p_rstaHistory | Property |  |
| FB_SeqControl | p_sActStep | Property |  |
| FB_SeqControl | p_tmStepTime | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqStart` | `BOOL` | `` | Request go to start step at rising edge |
| `i_rnActSeqStep` | `REFERENCE TO INT` | `` |  |
| `i_sActSeqStep` | `STRING` | `` | String value of requested step, only used for stephistory. Use {attribute &#39;to_string&#39;} by ENUM of sequencesteps |




## Methods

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
