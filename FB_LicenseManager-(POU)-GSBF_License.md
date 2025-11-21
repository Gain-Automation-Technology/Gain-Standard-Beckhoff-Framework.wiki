[Home](Home) · [POUs](POUs) · [GSBF_License](GSBF_License-library)

# FB_LicenseManager (FUNCTION_BLOCK)

Source: [GSBF_License/POUs/1_Management_Layer/LicenseManagement/FB_LicenseManager.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_License/blob/main/GSBF_License/POUs/1_Management_Layer/LicenseManagement/FB_LicenseManager.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `q_bReqomacPackml_Stop` | Output | `BOOL` | | Request to omac packml to go to the stop state |
| `FB_init` | Method | `BOOL` | | Fb init |
| `m_Main` | Method | `` | | Main method implementation |
| `p_bValid` | Property | `BOOL` | |  |
| `p_tmRemainingShutDownTime` | Property | `TIME` | |  |

## Declaration

```st
{attribute 'conditionalshow'}
{attribute 'conditionalshow_all_locals'}
{attribute 'hide_all_locals'}
FUNCTION_BLOCK INTERNAL FB_LicenseManager
VAR_OUTPUT
	{attribute 'TcNoSymbol'}
	q_bReqomacPackml_Stop			: BOOL;		// Request to omac packml to go to the stop state
END_VAR
VAR

// States
	{attribute 'TcNoSymbol'}
	s_bOemLicenseValid				: BOOL;	//License is validated by the license manager
	{attribute 'TcNoSymbol'}    	
	s_tmActionDelay					: TIME := T#1H;
	{attribute 'TcNoSymbol'}    	
	s_eNotValidAction				: E_LicenseNotValidAction := E_LicenseNotValidAction.Invalid;
	
// Delay timers	
	{attribute 'TcNoSymbol'}
	s_tonNotValid					: TON;
	{attribute 'TcNoSymbol'}
	s_tonReadLicenses				: TON;
	{attribute 'TcNoSymbol'}
	s_tonShutDown_WaitPackmlState	: TON;
	
// Function blocks	
	{attribute 'TcNoSymbol'}
	s_fbGetLicenses 				: FB_GetLicensesEx;
	{attribute 'TcNoSymbol'}
	s_fbPlcStop						: PLC_Stop;
	{attribute 'TcNoSymbol'}
	s_fbConfig						: TC_Config;

// Local system time
	{attribute 'TcNoSymbol'}
	s_stLocalTime					: TIMESTRUCT;		(* year/month/day/hour/minute/second/ms *)
	{attribute 'TcNoSymbol'}    	
	s_nActSecond					: WORD;
	{attribute 'TcNoSymbol'}    	
	s_nPrevSecond					: WORD;
END_VAR
```

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bReqomacPackml_Stop` | `BOOL` | `` | Request to omac packml to go to the stop state |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bOemLicenseValid` | `BOOL` | `` | License is validated by the license manager |
| `s_tmActionDelay` | `TIME` | `T#1H` |  |
| `s_eNotValidAction` | [E_LicenseNotValidAction](E_LicenseNotValidAction-%28DUT%29-GSBF_License) | `E_LicenseNotValidAction.Invalid` |  |
| `s_tonNotValid` | `TON` | `` | Delay timers |
| `s_tonReadLicenses` | `TON` | `` |  |
| `s_tonShutDown_WaitPackmlState` | `TON` | `` |  |
| `s_fbGetLicenses` | `FB_GetLicensesEx` | `` | Function blocks |
| `s_fbPlcStop` | `PLC_Stop` | `` |  |
| `s_fbConfig` | `TC_Config` | `` |  |
| `s_stLocalTime` | `TIMESTRUCT` | `` | year/month/day/hour/minute/second/ms |
| `s_nActSecond` | `WORD` | `` |  |
| `s_nPrevSecond` | `WORD` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_CheckOemLicense` | `BOOL` |
| `_m_CovertToGUID` | `GUID` |
| `FB_init` | `BOOL` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bValid` | `BOOL` |
| `p_tmRemainingShutDownTime` | `TIME` |
