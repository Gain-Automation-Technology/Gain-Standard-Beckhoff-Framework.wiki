
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/_DUTs/ST_ECAT_PortAddr.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/_DUTs/ST_ECAT_PortAddr.TcDUT)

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

