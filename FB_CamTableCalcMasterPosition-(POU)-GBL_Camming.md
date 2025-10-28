

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL_Camming-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL_Camming Library</a>
	<a href="POUs-GBL_Camming.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL_Camming)</a>
</div>

# FB_CamTableCalcMasterPosition (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_Camming](GBL_Camming-library)

Source: [GBL_Camming/POUs/5_Auxiliary/NC functions/FB_CamTableCalcMasterPosition.TcPOU](GBL_Camming/POUs/5_Auxiliary/NC%20functions/FB_CamTableCalcMasterPosition.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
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


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CamTableCalcMasterPosition | m_CalcMasterPosition | Method | Calculate the master position from the actual slave position and cam table. |

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`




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
