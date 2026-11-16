
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/E_FB_GetDevices.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/E_FB_GetDevices.TcDUT)

# E_FB_GetDevices (ENUM)

## Class Diagram

```mermaid
classDiagram
    class E_FB_GetDevices {
        <<enumeration>>
        Idle = c_nSeqIdle
        Start = c_nSeqStart
        ReadDeviceIds,
        ReadDeviceTypes,
        ReadDeviceNetIds,
        ReadDeviceNames,
        Ready = c_nSeqReady
        Error = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_FB_GetDevices:::enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` | Idle step, do nothing |
| `Start` |``| `c_nSeqStart` | First step executed after a start osr of the sequence |
| `ReadDeviceIds,` |``| `` | Read all device IDs from the system |
| `ReadDeviceTypes,` |``| `` | Read the device type for each ID |
| `ReadDeviceNetIds,` |``| `` | Read the AMS NetId for each device |
| `ReadDeviceNames,` |``| `` | Read the device name for each ID |
| `Ready` |``| `c_nSeqReady` | Sequence is ready. |
| `Error` |``| `c_nSeqError` | Sequence is in error step. |

