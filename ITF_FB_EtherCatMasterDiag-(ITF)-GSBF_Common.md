
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_FB_EtherCatMasterDiag (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/ITF_FB_EtherCatMasterDiag.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/ITF_FB_EtherCatMasterDiag.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_FB_EtherCatMasterDiag {
        <<interface>>
        +p_itfAlarms : ITF_FB_EtherCatMasterDiag_Alarms
        +p_itfConfig : ITF_FB_EtherCatMasterDiag_Config
        +p_itfStatistics : ITF_FB_EtherCatMasterDiag_Statistics
        +p_stInformation : ST_EtherCATMasterInfo
        +m_AddToBlackList() BOOL
        +m_RemoveAllFromBlackList() BOOL
        +m_RemoveFromBlackList() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_EtherCatMasterDiag:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfAlarms` | [ITF_FB_EtherCatMasterDiag_Alarms](ITF_FB_EtherCatMasterDiag_Alarms-%28ITF%29-GSBF_Common) | Gets the interface to the alarms |
| `p_itfConfig` | [ITF_FB_EtherCatMasterDiag_Config](ITF_FB_EtherCatMasterDiag_Config-%28ITF%29-GSBF_Common) | Gets the interface to the configuration |
| `p_itfStatistics` | [ITF_FB_EtherCatMasterDiag_Statistics](ITF_FB_EtherCatMasterDiag_Statistics-%28ITF%29-GSBF_Common) | Gets the interface to the Statistics |
| `p_stInformation` | [ST_EtherCATMasterInfo](ST_EtherCATMasterInfo-%28DUT%29-GSBF_Common) | Get information about the EtherCat master such as name and configured slaves |
## Methods

<details>
<summary><strong>m_AddToBlackList</strong> → BOOL</summary>

Add a slave to the blacklist. Status of this slave is not checked.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nSlaveAddress` | `UINT` | INPUT | Address of the slave |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_RemoveAllFromBlackList</strong> → BOOL</summary>

Remove all slaves of a master from the blacklist. Status of all slaves are checked.

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_RemoveFromBlackList</strong> → BOOL</summary>

Remove a slave to the blacklist. Status of this slave is not checked.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nSlaveAddress` | `UINT` | INPUT | Address of the slave |

#### Returns
**BOOL**
</details>

