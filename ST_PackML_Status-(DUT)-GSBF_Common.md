
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_Status.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_Status.TcDUT)

# ST_PackML_Status (STRUCT)

## Class Diagram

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
    class ST_PackML_Status:::structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `sPackML_InstancePath` |`STRING`| `` | Local & Children; Instance path in the PackML hierarchy |
| `eActMode` |[E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common)| `E_PackML_Mode.Production` | Actual mode |
| `eReqMode` |[E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common)| `E_PackML_Mode.Production` | Requested mode |
| `eActState` |[E_PackML_State](E_PackML_State-%28DUT%29-GSBF_Common)| `` | Actual state |
| `eReqState` |[E_PackML_State](E_PackML_State-%28DUT%29-GSBF_Common)| `` | Requested state |
| `bStateComplete` |`BOOL`| `` | SC; Local state and children have state complete (to parent) |
| `nActSubState` |`INT`| `` | Active substate |
| `bAlwStateChange` |`BOOL`| `` | From parent |
| `bModeChangeInProcess` |`BOOL`| `` | Mode change in progress |
| `stReqCntrlCmd` |[ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-%28DUT%29-GSBF_Common)| `` | Requested control command bits |
| `eActCntrlCmd` |[E_PackML_CntrlCmd](E_PackML_CntrlCmd-%28DUT%29-GSBF_Common)| `` | Active control command |
| `bStateEntry` |`BOOL`| `` | TRUE on state entry |
| `bStateChangeInProcess` |`BOOL`| `` | State change in progress |
| `tmStateTime` |`TIME`| `` | Time in current state |
| `nReqSubState` |`INT`| `` | Requested substate |
| `bSubStateEntry` |`BOOL`| `` | TRUE on substate entry |
| `bChildrenStateComplete` |`BOOL`| `` | All children state complete |

