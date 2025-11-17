
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_FrameDiag/FB_EtherCat_FrameDiag.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_FrameDiag/FB_EtherCat_FrameDiag.TcPOU)

# FB_EtherCat_FrameDiag (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)
## Class Diagram

```mermaid
classDiagram
    class FB_EtherCat_FrameDiag {
        +wFrmXWcState : WORD
        +wReqZeroMask : WORD
        +bFrameWcStateOK : BOOL
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| wFrmXWcState | Input | WORD | FB_EtherCat_FrameDiag |  |
| wReqZeroMask | Input | WORD | FB_EtherCat_FrameDiag | / bit TRUE: require wFrmXWcState.bit = FALSE, bit FALSE: ignore wFrmXWcState.bit |
| bFrameWcStateOK | Output | BOOL | FB_EtherCat_FrameDiag |  |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `wFrmXWcState` | `WORD` |  |
| `wReqZeroMask` | `WORD` | / bit TRUE: require wFrmXWcState.bit = FALSE, bit FALSE: ignore wFrmXWcState.bit |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `bFrameWcStateOK` | `BOOL` |  |




