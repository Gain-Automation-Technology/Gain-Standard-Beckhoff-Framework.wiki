[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_EtherCat_FrameDiag (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_FrameDiag/FB_EtherCat_FrameDiag.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_FrameDiag/FB_EtherCat_FrameDiag.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `wFrmXWcState` | Input | `WORD` | |  |
| `wReqZeroMask` | Input | `WORD` | | / bit TRUE: require wFrmXWcState.bit = FALSE, bit FALSE: ignore wFrmXWcState.bit |
| `bFrameWcStateOK` | Output | `BOOL` | |  |

## Declaration

```st
FUNCTION_BLOCK FB_EtherCat_FrameDiag
VAR_INPUT
	wFrmXWcState: WORD;
	/// bit TRUE: require wFrmXWcState.bit = FALSE, bit FALSE: ignore wFrmXWcState.bit 
	wReqZeroMask: WORD := 16#FFFF;
END_VAR
VAR_OUTPUT
	bFrameWcStateOK: BOOL;
END_VAR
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
