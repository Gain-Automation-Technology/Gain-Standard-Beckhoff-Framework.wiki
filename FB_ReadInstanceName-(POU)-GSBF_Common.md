[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_ReadInstanceName (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/InstancePath/FB_ReadInstanceName.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/InstancePath/FB_ReadInstanceName.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_sPath` | Property | `T_MaxString` | |  |

## Description

FB to get the instance name.

## Declaration

```st
(* FB to get the instance name.*)
{attribute 'reflection'} 
FUNCTION_BLOCK FB_ReadInstanceName
VAR 
	{attribute 'instance-path'} 
    {attribute 'noinit'} 
    s_sPathFull		: T_MaxString;

	s_sInstancePath	: T_MaxString;
END_VAR
VAR CONSTANT
	c_nDeletePartsBackside 	: UDINT :=1;	//Delete parts to do at backside
	c_nDeletePartsFrontside : UDINT :=2;	//Delete parts to do at frontside
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_sPathFull` | `T_MaxString` | `` |  |
| `s_sInstancePath` | `T_MaxString` | `` |  |
| `c_nDeletePartsBackside` | `UDINT` | `1` | Delete parts to do at backside |
| `c_nDeletePartsFrontside` | `UDINT` | `2` | Delete parts to do at frontside |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_GetPathNames` | `BOOL` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_sPath` | `T_MaxString` |
