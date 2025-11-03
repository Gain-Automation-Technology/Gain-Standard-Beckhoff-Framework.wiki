
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_CntrlCmdBits.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_CntrlCmdBits.TcDUT)

# ST_PackML_CntrlCmdBits (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_PackML_CntrlCmdBits {
        BOOL bReset
        BOOL bStart
        BOOL bStop
        BOOL bHold
        BOOL bUnhold
        BOOL bSuspend
        BOOL bUnsuspend
        BOOL bAbort
        BOOL bClear
        BOOL bComplete
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_PackML_CntrlCmdBits structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `bReset` |`BOOL`| `` |  |
| `bStart` |`BOOL`| `` |  |
| `bStop` |`BOOL`| `` |  |
| `bHold` |`BOOL`| `` |  |
| `bUnhold` |`BOOL`| `` |  |
| `bSuspend` |`BOOL`| `` |  |
| `bUnsuspend` |`BOOL`| `` |  |
| `bAbort` |`BOOL`| `` |  |
| `bClear` |`BOOL`| `` |  |
| `bComplete` |`BOOL`| `` |  |

## Declaration

```st
TYPE ST_PackML_CntrlCmdBits :
STRUCT
	bReset			: BOOL;
	bStart			: BOOL;
	bStop			: BOOL;
	bHold			: BOOL;
	bUnhold			: BOOL;	
	bSuspend		: BOOL;
	bUnsuspend		: BOOL;
	bAbort			: BOOL;
	bClear			: BOOL;
	bComplete		: BOOL;
END_STRUCT
END_TYPE
```

