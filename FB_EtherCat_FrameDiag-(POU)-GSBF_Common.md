
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_FrameDiag/FB_EtherCat_FrameDiag.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_FrameDiag/FB_EtherCat_FrameDiag.TcPOU)


# FB_EtherCat_FrameDiag (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)


## Class Diagram
```mermaid
classDiagram
    class FB_EtherCat_FrameDiag {
        +wFrmXWcState : WORD
        +wReqZeroMask : WORD
        +bFrameWcStateOK : BOOL
    }
```

## 📥 Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `wFrmXWcState` | `WORD` |  |  |
| `wReqZeroMask` | `WORD` |  | / bit TRUE: require wFrmXWcState.bit = FALSE, bit FALSE: ignore wFrmXWcState.bit |




## 📤 Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `bFrameWcStateOK` | `BOOL` |  |  |






