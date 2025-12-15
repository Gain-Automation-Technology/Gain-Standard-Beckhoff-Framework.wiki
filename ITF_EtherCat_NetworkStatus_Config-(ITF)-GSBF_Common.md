
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_EtherCat_NetworkStatus_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/DUTs/ITF_EtherCat_NetworkStatus_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/DUTs/ITF_EtherCat_NetworkStatus_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_EtherCat_NetworkStatus_Config {
        <<interface>>
        +p_aitfCfgAlmECatSlaveDiag : ARRAY[0..3] OF ITF_AlarmHandler_Config
        +p_itfCfgAlmECatMaster : ITF_AlarmHandler_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_EtherCat_NetworkStatus_Config:::interfaceClass
```

## Properties

<details>
<summary><strong>p_aitfCfgAlmECatSlaveDiag</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ARRAY[0..3] OF ITF_AlarmHandler_Config</a></summary>

```st
PROPERTY p_aitfCfgAlmECatSlaveDiag : ARRAY[0..3] OF ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfCfgAlmECatMaster</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

```st
PROPERTY p_itfCfgAlmECatMaster : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

