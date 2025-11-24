
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_FrameDiag/FB_EtherCat_FrameDiag.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_FrameDiag/FB_EtherCat_FrameDiag.TcPOU)


# FB_EtherCat_FrameDiag (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)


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
| Name | Type | Description |
| ---- | ---- | ----------- |
| `wFrmXWcState` | `WORD` |  |
| `wReqZeroMask` | `WORD` | / bit TRUE: require wFrmXWcState.bit = FALSE, bit FALSE: ignore wFrmXWcState.bit |


## Outputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `bFrameWcStateOK` | `BOOL` |  |




