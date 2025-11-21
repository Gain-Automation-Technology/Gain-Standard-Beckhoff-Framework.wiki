[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_PackML (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/FB_PackML.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/FB_PackML.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_itfPackML_Parent` | Input | `ITF_PackML_Parent` | | Interface to the parent Omac PackML |
| `i_stPackML_Command` | Input | `ST_PackML_Command` | | Commands from a manager (Unit only) |
| `q_stStatus` | Output | `ST_PackML_Status` | |  |
| `m_AddChild` | Method | `BOOL` | | Add child |
| `m_Main` | Method | `` | | PackML control and handling.
Handles
- External commands
- mode requests, 
- state control, 
- alarm actions to PackML commands
- and PackML commands of the child EMs |
| `m_ReqAbort` | Method | `` | | Method to request abort state.
Returns TRUE if actual state is Aborting or Aborted. |
| `m_ReqClear` | Method | `` | | Method to request clear state.
Returns TRUE if actual state is NOT Aborting and NOT Aborted. |
| `m_ReqComplete` | Method | `` | | Method to request complete state.
Returns TRUE if actual state is Completing or Completed. |
| `m_ReqHold` | Method | `` | | Method to request hold state.
Returns TRUE if actual state is Holding or Held. |
| `m_ReqMode` | Method | `` | | Method to request a PackML mode.
Returns TRUE if actual mode is equal to requested mode. |
| `m_ReqReset` | Method | `` | | Method to request reset state.
Returns TRUE if actual state is Resetting or IDLE. |
| `m_ReqStart` | Method | `` | | Method to request execute state.
Returns TRUE if actual state is Starting or Execute. |
| `m_ReqStop` | Method | `` | | Method to request stop state from the modules logic.
Returns TRUE if actual state is Stopping or Stopped. |
| `m_ReqSuspend` | Method | `` | | Method to request suspend state.
Returns TRUE if actual state is Suspending or Suspended. |
| `m_ReqUnhold` | Method | `` | | Method to request unhold state.
Returns TRUE if actual state is NOT Holding and NOT Held. |
| `m_ReqUnsuspend` | Method | `` | | Method to request unsuspend state.
Returns TRUE if actual state is NOT Suspending and NOT Suspended. |
| `m_SetChildCommand` | Method | `BOOL` | | Set child command |
| `m_UpdateStatus` | Method | `` | | PackML status for an EM or unit. 
Gets the PackML status of the child EMs |
| `p_bAlwStateChange` | Property | `BOOL` | |  |
| `p_bCfgEnable` | Property | `BOOL` | |  |
| `p_bStaEnabled` | Property | `BOOL` | |  |
| `p_bStateComplete` | Property | `BOOL` | |  |
| `p_bStateEntry` | Property | `BOOL` | |  |
| `p_bSubStateEntry` | Property | `BOOL` | |  |
| [p_eActCntrlCmd](E_PackML_CntrlCmd-(DUT)-GSBF_Common) | Property | `E_PackML_CntrlCmd` | |  |
| [p_eActMode](E_PackML_Mode-(DUT)-GSBF_Common) | Property | `E_PackML_Mode` | |  |
| [p_eActReqMode](E_PackML_Mode-(DUT)-GSBF_Common) | Property | `E_PackML_Mode` | |  |
| [p_eActReqState](E_PackML_State-(DUT)-GSBF_Common) | Property | `E_PackML_State` | |  |
| [p_eActState](E_PackML_State-(DUT)-GSBF_Common) | Property | `E_PackML_State` | |  |
| [p_eReqMode](E_PackML_Mode-(DUT)-GSBF_Common) | Property | `E_PackML_Mode` | |  |
| `p_itfStatusManager` | Property | `ITF_PackML_StatusManager` | |  |
| `p_nActReqSubState` | Property | `INT` | |  |
| `p_nActSubState` | Property | `INT` | |  |
| `p_tmStateTime` | Property | `TIME` | |  |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_PackML EXTENDS FB_Base IMPLEMENTS ITF_PackML_Parent, ITF_PackML_Data, ITF_PackML_Command, ITF_PackML_Child
VAR_INPUT
	i_itfPackML_Parent				: ITF_PackML_Parent;	// Interface to the parent Omac PackML
	i_stPackML_Command				: ST_PackML_Command; 	// Commands from a manager (Unit only)
END_VAR
VAR_OUTPUT
	q_stStatus						: ST_PackML_Status;
END_VAR
VAR
// External Requests (methods calls from previous PLC cycle)
// These variable should NOT be observed/scoped and are hidden from online monitoring.
// Each PLC cycle they are resetted internally, this may lead to incorrect assumptions/observations
// Use the variables in _m_SetActCntrlCmd for debugging purposes
{attribute 'hide'}
	s_eParentReqMode				: E_PackML_Mode;
{attribute 'hide'}
	s_stParentCntrlBits				: ST_PackML_CntrlCmdBits;
{attribute 'hide'} 
	s_eExtReqMode					: E_PackML_Mode;
{attribute 'hide'}
	s_eExtCntrlCmd					: E_PackML_CntrlCmd;
{attribute 'hide'}	
	s_stExtCntrlBits				: ST_PackML_CntrlCmdBits; 
	
// PackML control
	s_stConfig						: ST_PackML_Config;	
	s_stStatus						: ST_PackML_Status;
	s_astPackML_ChildrenList		: ARRAY[1..Param_PackML.c_nMaxNrOfChildrenPerParent] OF ST_PackML_Child;
	
// Local var
	s_bStaEnabled			: BOOL;
	s_bCfgParentless		: BOOL;
	s_nCfgNrOfChildren		: INT;
	
	s_fbStateCtrl			: FB_SeqControl;
	s_fbSubStateCtrl		: FB_SeqControl;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_itfPackML_Parent` | [ITF_PackML_Parent](ITF_PackML_Parent-%28ITF%29-GSBF_Common) | `` | Interface to the parent Omac PackML |
| `i_stPackML_Command` | [ST_PackML_Command](ST_PackML_Command-%28DUT%29-GSBF_Common) | `` | Commands from a manager (Unit only) |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stStatus` | [ST_PackML_Status](ST_PackML_Status-%28DUT%29-GSBF_Common) | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_eParentReqMode` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common) | `` | Use the variables in _m_SetActCntrlCmd for debugging purposes |
| `s_stParentCntrlBits` | [ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-%28DUT%29-GSBF_Common) | `` |  |
| `s_eExtReqMode` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common) | `` |  |
| `s_eExtCntrlCmd` | [E_PackML_CntrlCmd](E_PackML_CntrlCmd-%28DUT%29-GSBF_Common) | `` |  |
| `s_stExtCntrlBits` | [ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-%28DUT%29-GSBF_Common) | `` |  |
| `s_stConfig` | [ST_PackML_Config](ST_PackML_Config-%28DUT%29-GSBF_Common) | `` | PackML control |
| `s_stStatus` | [ST_PackML_Status](ST_PackML_Status-%28DUT%29-GSBF_Common) | `` |  |
| `s_astPackML_ChildrenList` | [ARRAY[1..Param_PackML.c_nMaxNrOfChildrenPerParent] OF ST_PackML_Child](ST_PackML_Child-%28DUT%29-GSBF_Common) | `` |  |
| `s_bStaEnabled` | `BOOL` | `` |  |
| `s_bCfgParentless` | `BOOL` | `` |  |
| `s_nCfgNrOfChildren` | `INT` | `` |  |
| `s_fbStateCtrl` | [FB_SeqControl](FB_SeqControl-%28POU%29-GSBF_Common) | `` |  |
| `s_fbSubStateCtrl` | [FB_SeqControl](FB_SeqControl-%28POU%29-GSBF_Common) | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_CheckChildAtFurtherState` | `BOOL` |
| `_m_CheckChildAtNextState` | `BOOL` |
| `_m_GetChildrenStatus` | `` |
| `_m_Init` | `` |
| `_m_ModeControl` | `` |
| `_m_SetActCntrlCmd` | `` |
| `_m_SetChildrenCommands` | `` |
| `_m_SetReqMode` | `` |
| `_m_StateModel` | `` |
| `_m_SubStates` | `BOOL` |
| `m_AddChild` | `BOOL` |
| `m_Main` | `` |
| `m_ReqAbort` | `` |
| `m_ReqClear` | `` |
| `m_ReqComplete` | `` |
| `m_ReqHold` | `` |
| `m_ReqMode` | `` |
| `m_ReqReset` | `` |
| `m_ReqStart` | `` |
| `m_ReqStop` | `` |
| `m_ReqSuspend` | `` |
| `m_ReqUnhold` | `` |
| `m_ReqUnsuspend` | `` |
| `m_SetChildCommand` | `BOOL` |
| `m_UpdateStatus` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bAlwStateChange` | `BOOL` |
| `p_bCfgEnable` | `BOOL` |
| `p_bStaEnabled` | `BOOL` |
| `p_bStateComplete` | `BOOL` |
| `p_bStateEntry` | `BOOL` |
| `p_bSubStateEntry` | `BOOL` |
| `p_eActCntrlCmd` | `E_PackML_CntrlCmd` |
| `p_eActMode` | `E_PackML_Mode` |
| `p_eActReqMode` | `E_PackML_Mode` |
| `p_eActReqState` | `E_PackML_State` |
| `p_eActState` | `E_PackML_State` |
| `p_eReqMode` | `E_PackML_Mode` |
| `p_itfStatusManager` | `ITF_PackML_StatusManager` |
| `p_nActReqSubState` | `INT` |
| `p_nActSubState` | `INT` |
| `p_tmStateTime` | `TIME` |
