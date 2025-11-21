[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_ProgramError (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/ProgramError/FB_ProgramError.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/ProgramError/FB_ProgramError.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bReqReset` | Input | `BOOL` | | Reset all program errors on rising edge |
| `q_bStaError` | Output | `BOOL` | | One or more program errors are active |
| `q_bStaArrayFull` | Output | `BOOL` | | Maximum number of program errors has been exceeded, no more errors are logged |
| `m_CmdReset` | Method | `` | | Methode to reset all program errors |
| `m_CmdSet` | Method | `` | | Methode to set a program error and write to the logs |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_bStaError` | Property | `BOOL` | | If true, the alarm is active. |
| [p_stLastErrorData](ST_ProgramError-(DUT)-GSBF_Common) | Property | `ST_ProgramError` | | Data of the last program error |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
| `s_stLastErrorData` | [ST_ProgramError](ST_ProgramError-%28DUT%29-GSBF_Common) | `` |  |
| `s_astErrorData` | [ARRAY[0..Param_System.c_nMaxNrOfProgramErrors-1] OF ST_ProgramError](ST_ProgramError-%28DUT%29-GSBF_Common) | `` |  |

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
| `p_bStaError` | `BOOL` |
| `p_stLastErrorData` | `ST_ProgramError` |
