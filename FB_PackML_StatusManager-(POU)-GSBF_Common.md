[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_PackML_StatusManager (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `q_astPackML_status` | Output | `ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status` | | Array with PackML statusses per FB_PackML |
| `m_AddChild` | Method | `BOOL` | | Add child |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_bStaEnabled` | Property | `BOOL` | |  |
| `p_itfStatusManager` | Property | `ITF_PackML_StatusManager` | |  |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_PackML_StatusManager EXTENDS FB_Base IMPLEMENTS ITF_PackML_StatusManager
VAR_OUTPUT
	q_astPackML_status				: ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status; // Array with PackML statusses per FB_PackML
END_VAR
VAR
	s_aitfPackMLinterface_List		: ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ITF_PackML_Child; 
END_VAR
```

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_astPackML_status` | [ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status](ST_PackML_Status-%28DUT%29-GSBF_Common) | `` | Array with PackML statusses per FB_PackML |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_aitfPackMLinterface_List` | [ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ITF_PackML_Child](ITF_PackML_Child-%28ITF%29-GSBF_Common) | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_AddChild` | `BOOL` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaEnabled` | `BOOL` |
| `p_itfStatusManager` | `ITF_PackML_StatusManager` |
