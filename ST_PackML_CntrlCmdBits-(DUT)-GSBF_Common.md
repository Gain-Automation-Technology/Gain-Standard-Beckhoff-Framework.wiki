
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_CntrlCmdBits.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_CntrlCmdBits.TcDUT)

# ST_PackML_CntrlCmdBits (STRUCT)

## Class Diagram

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
    class ST_PackML_CntrlCmdBits:::structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `bReset` |`BOOL`| `` | Reset request |
| `bStart` |`BOOL`| `` | Start request |
| `bStop` |`BOOL`| `` | Stop request |
| `bHold` |`BOOL`| `` | Hold request |
| `bUnhold` |`BOOL`| `` | Unhold request |
| `bSuspend` |`BOOL`| `` | Suspend request |
| `bUnsuspend` |`BOOL`| `` | Unsuspend request |
| `bAbort` |`BOOL`| `` | Abort request |
| `bClear` |`BOOL`| `` | Clear request |
| `bComplete` |`BOOL`| `` | Complete request |

