[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/HMI/HMI_Base/FB_HMI_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/HMI/HMI_Base/FB_HMI_Base.TcPOU)

# FB_HMI_Base (FUNCTION_BLOCK)

## Description

FunctionBlock to control, update statusses for HMI and to link an HMI block to a CM, EM, Unit or other function which has ITF_Hmi_ModuleBase implemented.

## Declaration

```st
(* FunctionBlock to control, update statusses for HMI and to link an HMI block to a CM, EM, Unit or other function which has ITF_Hmi_ModuleBase implemented. *)
FUNCTION_BLOCK FB_HMI_Base EXTENDS FB_Base IMPLEMENTS ITF_Hmi_Base
VAR_INPUT
	i_itfModule			: ITF_Hmi_ModuleBase; // Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented
END_VAR
VAR
	s_nIndex			: UINT;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_itfModule` | `ITF_Hmi_ModuleBase` | `` | Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nIndex` | `UINT` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_HmiControl` | `` |
| `m_HmiUpdateStates` | `` |
