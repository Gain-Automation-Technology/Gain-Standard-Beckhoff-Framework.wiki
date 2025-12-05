
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/ST_HmiButtonToHmi.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/ST_HmiButtonToHmi.TcDUT)

# ST_HmiButtonToHmi (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_HmiButtonToHmi {
        BOOL bEnabled
        BOOL bState
        BOOL bProcessState
        BOOL bInvisible
        E_HmiButtonType eCfgButtonType
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_HmiButtonToHmi structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `bEnabled` |`BOOL`| `` |  |
| `bState` |`BOOL`| `` |  |
| `bProcessState` |`BOOL`| `` |  |
| `bInvisible` |`BOOL`| `` |  |
| `eCfgButtonType` |[E_HmiButtonType](E_HmiButtonType-%28DUT%29-GSBF_HMI)| `` |  |

## Declaration

```st
TYPE ST_HmiButtonToHmi :
STRUCT
	bEnabled		: BOOL;
	bState			: BOOL;
	bProcessState	: BOOL;
	bInvisible		: BOOL;
	eCfgButtonType	: E_HmiButtonType;
END_STRUCT
END_TYPE
```

