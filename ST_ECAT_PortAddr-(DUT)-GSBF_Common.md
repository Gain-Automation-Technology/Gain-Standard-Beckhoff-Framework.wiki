
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/ST_ECAT_PortAddr.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/ST_ECAT_PortAddr.TcDUT)

# ST_ECAT_PortAddr (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_ECAT_PortAddr {
        UINT portA
        UINT portB
        UINT portC
        UINT portD
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_ECAT_PortAddr structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `portA` |`UINT`| `` |  |
| `portB` |`UINT`| `` |  |
| `portC` |`UINT`| `` |  |
| `portD` |`UINT`| `` |  |

## Declaration

```st
TYPE ST_ECAT_PortAddr :
STRUCT
	portA: UINT;
	portB: UINT;
	portC: UINT;
	portD: UINT;
END_STRUCT
END_TYPE
```

