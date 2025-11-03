
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_FrameDiag/FB_EtherCat_FrameDiag.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_FrameDiag/FB_EtherCat_FrameDiag.TcPOU)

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




## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `wFrmXWcState` | `WORD` | `` |  |
| `wReqZeroMask` | `WORD` | `16#FFFF` | / bit TRUE: require wFrmXWcState.bit = FALSE, bit FALSE: ignore wFrmXWcState.bit |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `bFrameWcStateOK` | `BOOL` | `` |  |



