[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/4_Control_Modules/CM_MotionGroup_Base/CM_MotionGroup_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/4_Control_Modules/CM_MotionGroup_Base/CM_MotionGroup_Base.TcPOU)

# CM_MotionGroup_Base (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK CM_MotionGroup_Base EXTENDS FB_CM_Base IMPLEMENTS ITF_CM_MotionGroup_Base
VAR_INPUT
	/// Reference to configuration of ST_CM_MotionGroup_Base_Config
	i_stConfig: ST_CM_MotionGroup_Base_Config;
END_VAR
VAR
	/// Hardware var
	
	IQ_AxisGroup : AXES_GROUP_REF;
	
	/// MC functions 
	s_fbGroupStop			:	MC_GroupStop;
	s_fbGroupHalt			:	MC_GroupHalt;
		
	s_fbGroupEnable			:	MC_GroupEnable;
	s_fbGroupDisable		:	MC_GroupDisable;
	s_fbGroupReset			:	MC_GroupReset;
	s_fbGroupReadStatus		:	MC_GroupReadStatus;
	s_fbGroupReadError		:	MC_GroupReadError;
	s_fbUngroupAllAxes		:	MC_UngroupAllAxes;		

	/// Alarms	
	s_fbAlmGroupCommand	: FB_AlarmHandler;
	s_fbAlmGroupError	: FB_AlarmHandler;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` | [ST_CM_MotionGroup_Base_Config](ST_CM_MotionGroup_Base_Config-%28DUT%29-GBL_XTS) | `` | / Reference to configuration of ST_CM_MotionGroup_Base_Config |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `IQ_AxisGroup` | `AXES_GROUP_REF` | `` |  |
| `s_fbGroupStop` | `MC_GroupStop` | `` |  |
| `s_fbGroupHalt` | `MC_GroupHalt` | `` |  |
| `s_fbGroupEnable` | `MC_GroupEnable` | `` |  |
| `s_fbGroupDisable` | `MC_GroupDisable` | `` |  |
| `s_fbGroupReset` | `MC_GroupReset` | `` |  |
| `s_fbGroupReadStatus` | `MC_GroupReadStatus` | `` |  |
| `s_fbGroupReadError` | `MC_GroupReadError` | `` |  |
| `s_fbUngroupAllAxes` | `MC_UngroupAllAxes` | `` |  |
| `s_fbAlmGroupCommand` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmGroupError` | `FB_AlarmHandler` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_CallMCFunctions` | `` |
| `m_GroupDisable` | `BOOL` |
| `m_GroupEnable` | `BOOL` |
| `m_GroupHalt` | `BOOL` |
| `m_GroupReset` | `` |
| `m_GroupStop` | `BOOL` |
| `m_Main` | `` |
| `m_UngroupAllAxes` | `BOOL` |
| `m_UpdateGroupState` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaAllAxesStanding` | `BOOL` |
| `p_bStaEnable` | `= 'call'}` |
| `p_bStaGroupDisabled` | `BOOL` |
| `p_bStaGroupErrorStop` | `BOOL` |
| `p_rstAxesGroupRef` | `REFERENCE TO AXES_GROUP_REF` |
| `p_rstConfig` | `` |
