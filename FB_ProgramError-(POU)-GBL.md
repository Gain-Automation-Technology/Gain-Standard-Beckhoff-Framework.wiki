[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/FB_ProgramError.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/FB_ProgramError.TcPOU)

# FB_ProgramError (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_ProgramError EXTENDS FB_Base IMPLEMENTS ITF_ProgramError
VAR_INPUT
	i_bReqReset				: BOOL;		// Reset all program errors on rising edge
END_VAR
VAR_OUTPUT
	q_bStaError				: BOOL;		// One or more program errors are active
	q_bStaArrayFull			: BOOL;		// Maximum number of program errors has been exceeded, no more errors are logged
END_VAR
VAR	
// Local var
	s_stLastErrorData		: ST_ProgramError;
	s_astErrorData			: ARRAY[0..Param_System.c_nMaxNrOfProgramErrors-1] OF ST_ProgramError;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqReset` | `BOOL` | `` | Reset all program errors on rising edge |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaError` | `BOOL` | `` | One or more program errors are active |
| `q_bStaArrayFull` | `BOOL` | `` | Maximum number of program errors has been exceeded, no more errors are logged |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_stLastErrorData` | [ST_ProgramError](ST_ProgramError-%28DUT%29-GBL) | `` |  |
| `s_astErrorData` | `ARRAY[0..Param_System.c_nMaxNrOfProgramErrors-1] OF ST_ProgramError` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_AddLastError` | `` |
| `m_CmdReset` | `` |
| `m_CmdSet` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaError` | `` |
| `p_stLastErrorData` | `` |
