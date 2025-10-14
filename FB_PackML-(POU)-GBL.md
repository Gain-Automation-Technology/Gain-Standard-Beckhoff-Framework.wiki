[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PackML/FB_PackML.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/PackML/FB_PackML.TcPOU)

# FB_PackML (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_PackML EXTENDS FB_Base IMPLEMENTS ITF_PackML_Parent, ITF_PackML_Data, ITF_PackML_Command, ITF_PackML_Child
VAR_INPUT
	i_itfPackML_Parent				: ITF_PackML_Parent;	// Interface to the parent Omac PackML
	i_stAlarmStates					: ST_AlarmCollector_ActionStates; // Actual collected ActionStates from the AlarmCollector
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
//	s_itfStatusManager				: ITF_PackML_StatusManager;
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
| `i_itfPackML_Parent` | `ITF_PackML_Parent` | `` | Interface to the parent Omac PackML |
| `i_stAlarmStates` | [ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL) | `` | Actual collected ActionStates from the AlarmCollector |
| `i_stPackML_Command` | [ST_PackML_Command](ST_PackML_Command-%28DUT%29-GBL) | `` | Commands from a manager (Unit only) |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stStatus` | [ST_PackML_Status](ST_PackML_Status-%28DUT%29-GBL) | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_eParentReqMode` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GBL) | `` | Use the variables in _m_SetActCntrlCmd for debugging purposes |
| `s_stParentCntrlBits` | [ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-%28DUT%29-GBL) | `` |  |
| `s_eExtReqMode` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GBL) | `` |  |
| `s_eExtCntrlCmd` | [E_PackML_CntrlCmd](E_PackML_CntrlCmd-%28DUT%29-GBL) | `` |  |
| `s_stExtCntrlBits` | [ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-%28DUT%29-GBL) | `` |  |
| `s_stConfig` | [ST_PackML_Config](ST_PackML_Config-%28DUT%29-GBL) | `` | s_itfStatusManager				: ITF_PackML_StatusManager; |
| `s_stStatus` | [ST_PackML_Status](ST_PackML_Status-%28DUT%29-GBL) | `` |  |
| `s_astPackML_ChildrenList` | `ARRAY[1..Param_PackML.c_nMaxNrOfChildrenPerParent] OF ST_PackML_Child` | `` |  |
| `s_bStaEnabled` | `BOOL` | `` |  |
| `s_bCfgParentless` | `BOOL` | `` |  |
| `s_nCfgNrOfChildren` | `INT` | `` |  |
| `s_fbStateCtrl` | `FB_SeqControl` | `` |  |
| `s_fbSubStateCtrl` | `FB_SeqControl` | `` |  |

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
| `p_bAlwStateChange` | `= 'call'}` |
| `p_bCfgEnable` | `= 'call'}` |
| `p_bStaEnabled` | `= 'call'}` |
| `p_bStateComplete` | `= 'call'}` |
| `p_bStateEntry` | `= 'call'}` |
| `p_bSubStateEntry` | `= 'call'}` |
| `p_eActCntrlCmd` | `= 'call'}` |
| `p_eActMode` | `= 'call'}` |
| `p_eActReqMode` | `= 'call'}` |
| `p_eActReqState` | `= 'call'}` |
| `p_eActState` | `= 'call'}` |
| `p_eReqMode` | `= 'call'}` |
| `p_itfStatusManager` | `ITF_PackML_StatusManager` |
| `p_nActReqSubState` | `= 'call'}` |
| `p_nActSubState` | `= 'call'}` |
| `p_tmStateTime` | `= 'call'}` |
