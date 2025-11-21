
<div style="margin-bottom: 12px;">
	<a href="GSBF_Camming-library" style="text-decoration:none;">⬅️ Back to GSBF_Camming Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Camming](GSBF_Camming-library)

Source: [GSBF_Camming/POUs/5_Auxiliary/NC%20functions/FB_CamTableCalcMasterPosition.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Camming/blob/main/GSBF_Camming/POUs/5_Auxiliary/NC%20functions/FB_CamTableCalcMasterPosition.TcPOU)


# FB_CamTableCalcMasterPosition (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

Calculate the master position from the actual slave position and cam table.

## Class Diagram
```mermaid
classDiagram
    class FB_CamTableCalcMasterPosition {
        +m_CalcMasterPosition()
    }

    class FB_Base {
    }

    FB_CamTableCalcMasterPosition --|> FB_Base : extends
```





## Inputs
| Method | Name | Type | Description |
| ------ | ---- | ---- | ----------- |
| `m_CalcMasterPosition` | `i_bStartSequence` | `BOOL` |  |
| `m_CalcMasterPosition` | `i_fSlavePosition` | `LREAL` |  |
| `m_CalcMasterPosition` | `i_nCamTableIndex` | `UINT` |  |
| `m_CalcMasterPosition` | `i_fMasterOffset` | `LREAL` |  |
| `m_CalcMasterPosition` | `i_fSlaveOffset` | `LREAL` |  |
| `m_CalcMasterPosition` | `i_fMasterScaling` | `LREAL` |  |
| `m_CalcMasterPosition` | `i_fSlaveScaling` | `LREAL` |  |
| `m_CalcMasterPosition` | `i_fMasterStartPosition` | `LREAL` |  |
| `m_CalcMasterPosition` | `i_fMasterAccuracy` | `LREAL` |  |
| `m_CalcMasterPosition` | `i_fMasterModuloFactor` | `LREAL` |  |

## Outputs
| Method | Name | Type | Description |
| ------ | ---- | ---- | ----------- |
| `m_CalcMasterPosition` | `q_fMinMasterPosition` | `LREAL` |  |
| `m_CalcMasterPosition` | `q_fMaxMasterPosition` | `LREAL` |  |



## Methods
<details>
<summary><strong>m_CalcMasterPosition</strong> → BOOL</summary>

Calculate the master position from the actual slave position and cam table.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bStartSequence` | `BOOL` | INPUT |  |
| `i_fSlavePosition` | `LREAL` | INPUT |  |
| `i_nCamTableIndex` | `UINT` | INPUT |  |
| `i_fMasterOffset` | `LREAL` | INPUT |  |
| `i_fSlaveOffset` | `LREAL` | INPUT |  |
| `i_fMasterScaling` | `LREAL` | INPUT |  |
| `i_fSlaveScaling` | `LREAL` | INPUT |  |
| `i_fMasterStartPosition` | `LREAL` | INPUT |  |
| `i_fMasterAccuracy` | `LREAL` | INPUT |  |
| `i_fMasterModuloFactor` | `LREAL` | INPUT |  |
| `q_fMinMasterPosition` | `LREAL` | OUTPUT |  |
| `q_fMaxMasterPosition` | `LREAL` | OUTPUT |  |
#### Returns
**BOOL**
</details>
