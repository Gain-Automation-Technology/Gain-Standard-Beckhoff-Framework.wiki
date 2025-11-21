[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_HMI_Base (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/HMI/HMI_Base/FB_HMI_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/HMI/HMI_Base/FB_HMI_Base.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_itfModule` | Input | `ITF_Hmi_ModuleBase` | | Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented |
| `m_HmiControl` | Method | `` | | Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables. |
| `m_HmiUpdateStates` | Method | `` | | Write relevant status/data towards HMI. |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

FunctionBlock to control, update statusses for HMI and to link an HMI block to a CM, EM, Unit or other function which has ITF_Hmi_ModuleBase implemented.

## Declaration

```st
(* FunctionBlock to control, update statusses for HMI and to link an HMI block to a CM, EM, Unit or other function which has ITF_Hmi_ModuleBase implemented. *)
FUNCTION_BLOCK FB_HMI_Base EXTENDS FB_Base IMPLEMENTS ITF_Hmi_Base
VAR_INPUT
	i_itfModule			: ITF_Hmi_ModuleBase; // Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_itfModule` | [ITF_Hmi_ModuleBase](ITF_Hmi_ModuleBase-%28ITF%29-GSBF_Common) | `` | Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_HmiControl` | `` |
| `m_HmiUpdateStates` | `` |
