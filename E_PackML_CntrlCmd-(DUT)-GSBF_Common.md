
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_CntrlCmd.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_CntrlCmd.TcDUT)

# E_PackML_CntrlCmd (ENUM)

## Class Diagram

```mermaid
classDiagram
    class E_PackML_CntrlCmd {
        <<enumeration>>
        Undefined = 0
        Reset = 1
        Start = 2
        Stop = 3
        Hold = 4
        Unhold = 5
        Suspend = 6
        Unsuspend = 7
        Abort = 8
        Clear = 9
        Complete = 10
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_PackML_CntrlCmd:::enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Undefined` |``| `0` | No PackML command set |
| `Reset` |``| `1` | Command a reset |
| `Start` |``| `2` | Command a start |
| `Stop` |``| `3` | Command a stop |
| `Hold` |``| `4` | Command a hold |
| `Unhold` |``| `5` | Command to release hold |
| `Suspend` |``| `6` | Command a suspend |
| `Unsuspend` |``| `7` | Command to release suspend |
| `Abort` |``| `8` | Command an abort |
| `Clear` |``| `9` | Command a clear |
| `Complete` |``| `10` | Command a complete |

