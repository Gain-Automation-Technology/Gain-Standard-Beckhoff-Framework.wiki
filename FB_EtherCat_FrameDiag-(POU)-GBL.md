[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_FrameDiag/FB_EtherCat_FrameDiag.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_FrameDiag/FB_EtherCat_FrameDiag.TcPOU)

# FB_EtherCat_FrameDiag (FUNCTION_BLOCK)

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
