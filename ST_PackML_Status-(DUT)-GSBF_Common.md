
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_Status.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_Status.TcDUT)

# ST_PackML_Status (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_PackML_Status {
        STRING sPackML_InstancePath
        E_PackML_Mode eActMode
        E_PackML_Mode eReqMode
        E_PackML_State eActState
        E_PackML_State eReqState
        BOOL bStateComplete
        BOOL bAlwStateChange
        BOOL bModeChangeInProcess
        BOOL bStateEntry
        BOOL bStateChangeInProcess
        BOOL bSubStateEntry
        BOOL bChildrenStateComplete
        INT nActSubState
        INT nReqSubState
        ST_PackML_CntrlCmdBits stReqCntrlCmd
        E_PackML_CntrlCmd eActCntrlCmd
        TIME tmStateTime
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_PackML_Status structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `sPackML_InstancePath` |`STRING`| `` | Local & Children |
| `eActMode` |[E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common)| `E_PackML_Mode.Production` |  |
| `eReqMode` |[E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common)| `E_PackML_Mode.Production` |  |
| `eActState` |[E_PackML_State](E_PackML_State-%28DUT%29-GSBF_Common)| `` |  |
| `eReqState` |[E_PackML_State](E_PackML_State-%28DUT%29-GSBF_Common)| `` |  |
| `bStateComplete` |`BOOL`| `` | SC; Local state and children have state complete (to parent) |
| `nActSubState` |`INT`| `` |  |
| `bAlwStateChange` |`BOOL`| `` | From parent |
| `bModeChangeInProcess` |`BOOL`| `` |  |
| `stReqCntrlCmd` |[ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-%28DUT%29-GSBF_Common)| `` |  |
| `eActCntrlCmd` |[E_PackML_CntrlCmd](E_PackML_CntrlCmd-%28DUT%29-GSBF_Common)| `` |  |
| `bStateEntry` |`BOOL`| `` |  |
| `bStateChangeInProcess` |`BOOL`| `` |  |
| `tmStateTime` |`TIME`| `` |  |
| `nReqSubState` |`INT`| `` |  |
| `bSubStateEntry` |`BOOL`| `` |  |
| `bChildrenStateComplete` |`BOOL`| `` |  |

## Declaration

```st
TYPE ST_PackML_Status :
STRUCT
// Local & Children
	sPackML_InstancePath	: STRING;
	
	eActMode				: E_PackML_Mode :=  E_PackML_Mode.Production;
	eReqMode				: E_PackML_Mode :=  E_PackML_Mode.Production;
	eActState				: E_PackML_State;
	eReqState				: E_PackML_State;

	bStateComplete			: BOOL;	// SC; Local state and children have state complete (to parent)

	nActSubState			: INT;
	
	bAlwStateChange			: BOOL;		// From parent
	bModeChangeInProcess	: BOOL;
	stReqCntrlCmd			: ST_PackML_CntrlCmdBits;
	eActCntrlCmd			: E_PackML_CntrlCmd;
	bStateEntry				: BOOL;
	bStateChangeInProcess	: BOOL;
	tmStateTime				: TIME;
	nReqSubState			: INT;
	bSubStateEntry			: BOOL;
	bChildrenStateComplete	: BOOL;	
	
END_STRUCT
END_TYPE
```

