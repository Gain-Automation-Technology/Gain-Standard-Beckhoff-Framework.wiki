[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU)

# FB_PackML_StatusManager (FUNCTION_BLOCK)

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
| `q_astPackML_status` | `ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status` | `` | Array with PackML statusses per FB_PackML |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_aitfPackMLinterface_List` | `ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ITF_PackML_Child` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_AddChild` | `BOOL` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaEnabled` | `= 'call'}` |
| `p_itfStatusManager` | `ITF_PackML_StatusManager` |
