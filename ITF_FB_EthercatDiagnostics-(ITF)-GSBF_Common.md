
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_FB_EthercatDiagnostics (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/ITF_FB_EthercatDiagnostics.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/ITF_FB_EthercatDiagnostics.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_FB_EthercatDiagnostics {
        <<interface>>
        +p_aitfConfig : ARRAY[0..Param_EtherCatDiagnostics.c_nMaxNumberOfEtherCatMasters] OF ITF_FB_EtherCatMasterDiag_Config
        +m_AddToBlackList() BOOL
        +m_GetMasterById() ITF_FB_EtherCatMasterDiag
        +m_GetMasterByName() ITF_FB_EtherCatMasterDiag
        +m_RemoveAllFromBlackList() BOOL
        +m_RemoveFromBlackList() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_EthercatDiagnostics:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_aitfConfig` | [ARRAY[0..Param_EtherCatDiagnostics.c_nMaxNumberOfEtherCatMasters] OF ITF_FB_EtherCatMasterDiag_Config](ITF_FB_EtherCatMasterDiag_Config-%28ITF%29-GSBF_Common) | Gets the interface to the configuration |
## Methods

<details>
<summary><strong>m_AddToBlackList</strong> → BOOL</summary>

Add a slave to the blacklist. Status of this slave is not checked.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nMasterAddress` | `UDINT` | INPUT | Address/Device Id of the master |
| `i_nSlaveAddress` | `UINT` | INPUT | Address of the slave |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_GetMasterById</strong> → <a href="ITF_FB_EtherCatMasterDiag-%28ITF%29-GSBF_Common">ITF_FB_EtherCatMasterDiag</a></summary>

Get the interface of a master by the Device ID of the master

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nDeviceId` | `UINT` | INPUT |  |

#### Returns
**[ITF_FB_EtherCatMasterDiag](ITF_FB_EtherCatMasterDiag-%28ITF%29-GSBF_Common)**
</details>

<details>
<summary><strong>m_GetMasterByName</strong> → <a href="ITF_FB_EtherCatMasterDiag-%28ITF%29-GSBF_Common">ITF_FB_EtherCatMasterDiag</a></summary>

Get the interface of a master by the name of the master

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sDeviceName` | `STRING` | INPUT |  |

#### Returns
**[ITF_FB_EtherCatMasterDiag](ITF_FB_EtherCatMasterDiag-%28ITF%29-GSBF_Common)**
</details>

<details>
<summary><strong>m_RemoveAllFromBlackList</strong> → BOOL</summary>

Remove all slaves of a master from the blacklist. Status of all slaves are checked.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nMasterAddress` | `UDINT` | INPUT | Address/Device Id of the master |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_RemoveFromBlackList</strong> → BOOL</summary>

Remove a slave to the blacklist. Status of this slave is not checked.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nMasterAddress` | `UDINT` | INPUT | Address/Device Id of the master |
| `i_nSlaveAddress` | `UINT` | INPUT | Address of the slave |

#### Returns
**BOOL**
</details>

