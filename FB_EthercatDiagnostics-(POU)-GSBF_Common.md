
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/FB_EthercatDiagnostics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/FB_EthercatDiagnostics.TcPOU)


# FB_EthercatDiagnostics (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)
- [Implementation Notes](#implementation-notes)

Function to check the status of an entire EtherCAat system<br>	It check the status all masters and slave in the system.<br>	There is a possibility to add slave modules to a blacklist to ignore them

## Class Diagram
```mermaid
classDiagram
    class FB_EthercatDiagnostics {
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_itfAlarmCollector : ITF_AlarmCollector
        +p_aitfConfig : ARRAY[0..Param_EtherCatDiagnostics.c_nMaxNumberOfEtherCatMasters] OF ITF_FB_EtherCatMasterDiag_Config
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddToBlackList() : BOOL
        +m_GetMasterById() : ITF_FB_EtherCatMasterDiag
        +m_GetMasterByName() : ITF_FB_EtherCatMasterDiag
        +m_Main()
        +m_RemoveAllFromBlackList() : BOOL
        +m_RemoveFromBlackList() : BOOL
    }

    class FB_BaseExt {
    }

    FB_EthercatDiagnostics --|> FB_BaseExt : extends

    class ITF_FB_EthercatDiagnostics {
        <<interface>>
    }

    FB_EthercatDiagnostics ..|> ITF_FB_EthercatDiagnostics : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` |  | Enable checking. Alarm checking is active |
| `i_bReqReset` | `BOOL` |  | Reset alarms |
| `i_itfAlarmCollector` | `ITF_AlarmCollector` |  | Interface with alarm collector |











## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_aitfConfig` | `ARRAY[0..Param_EtherCatDiagnostics.c_nMaxNumberOfEtherCatMasters] OF ITF_FB_EtherCatMasterDiag_Config` |  | Gets the interface to the configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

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
**ITF_FB_EtherCatMasterDiag**
</details>
<details>
<summary><strong>m_GetMasterByName</strong> → <a href="ITF_FB_EtherCatMasterDiag-%28ITF%29-GSBF_Common">ITF_FB_EtherCatMasterDiag</a></summary>

Get the interface of a master by the name of the master
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sDeviceName` | `STRING` | INPUT |  |
#### Returns
**ITF_FB_EtherCatMasterDiag**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Data readed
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

---

## Implementation Notes

# EtherCAT Diagnostics Example -- Code Explanation

This document explains the structure and functionality of a TwinCAT PLC
program that uses the `FB_EthercatDiagnostics` function block to monitor
EtherCAT masters and slaves.

------------------------------------------------------------------------

## Program Declaration

``` pascal
PROGRAM MAIN
VAR
    s_fbEtherCATDiag  : FB_EthercatDiagnostics;
    s_itfMaster1      : ITF_FB_EtherCatMasterDiag;
    s_itfMaster2      : ITF_FB_EtherCatMasterDiag;
    s_stMaster1Info   : ST_EtherCATMasterInfo;
    s_stMaster2Info   : ST_EtherCATMasterInfo;
    s_aitfConfig      : ARRAY[0..Param_EtherCatDiagnostics.c_nMaxNumberOfEtherCatMasters] 
                        OF ITF_FB_EtherCatMasterDiag_Config;
END_VAR
```

### Explanation

-   **s_fbEtherCATDiag**\
    Instance of the `FB_EthercatDiagnostics` function block.\
    Responsible for monitoring EtherCAT masters and slaves.

-   **s_itfMaster1, s_itfMaster2**\
    Interfaces used to access diagnostic data of individual EtherCAT
    masters.

-   **s_stMaster1Info, s_stMaster2Info**\
    Structures that store detailed diagnostic information about each
    EtherCAT master.

-   **s_aitfConfig**\
    An array of configuration interfaces, one for each possible EtherCAT
    master.\
    The maximum number of masters is defined by:

``` pascal
Param_EtherCatDiagnostics.c_nMaxNumberOfEtherCatMasters
```

------------------------------------------------------------------------

## Alarm Configuration

``` pascal
// Alarm configuration
s_aitfConfig := s_fbEtherCATDiag.p_aitfConfig;
s_aitfConfig[0].p_itfCfgAlmMasterEtherCat.p_stCfgEventEntry := TC_EVENTS.TestEtherCat.EtherCATMaster;
s_aitfConfig[0].p_itfCfgAlmSlaveEtherCat.p_stCfgEventEntry := TC_EVENTS.TestEtherCat.EtherCATslave;
s_aitfConfig[1].p_itfCfgAlmMasterEtherCat.p_stCfgEventEntry := TC_EVENTS.TestEtherCat.EtherCATMaster;
s_aitfConfig[1].p_itfCfgAlmSlaveEtherCat.p_stCfgEventEntry := TC_EVENTS.TestEtherCat.EtherCATslave;
```

### Explanation

-   The configuration array from the diagnostics function block is
    assigned locally.
-   For each EtherCAT master:
    -   The master alarm configuration is linked to a TwinCAT event.
    -   The slave alarm configuration is linked to a TwinCAT event.
-   When a diagnostic event occurs, the configured TwinCAT event is
    triggered.

------------------------------------------------------------------------

## Enabling and Calling the Function Block

``` pascal
// Calling function
s_fbEtherCATDiag.i_bReqEnable := TRUE;
s_fbEtherCATDiag();
```

### Explanation

-   `i_bReqEnable := TRUE` enables the diagnostics.
-   The function block must be called cyclically to operate.

------------------------------------------------------------------------

## Retrieving Master Information

### Get Master by Device ID

``` pascal
s_itfMaster1 := s_fbEtherCATDiag.m_GetMasterById(i_nDeviceId := 1);
```

Retrieves a master interface using its device ID.

### Get Master by Device Name

``` pascal
s_itfMaster2 := s_fbEtherCATDiag.m_GetMasterByName(i_sDeviceName := 'Device 2 (EtherCAT)');
```

Retrieves a master interface using its configured device name.

------------------------------------------------------------------------

## Accessing Master Information

``` pascal
IF s_itfMaster1 <> 0 THEN
    s_stMaster1Info := s_itfMaster1.p_stInformation;
END_IF

IF s_itfMaster2 <> 0 THEN
    s_stMaster2Info := s_itfMaster2.p_stInformation;
END_IF
```

### Explanation

-   The interface is checked to ensure it is valid (not null).
-   If valid, the master information structure is accessed via
    `p_stInformation`.
-   The information is copied into a local structure for further
    processing.

------------------------------------------------------------------------

## Summary

This example demonstrates:

-   Instantiating and configuring an EtherCAT diagnostics function block
-   Linking alarm configurations to TwinCAT event entries
-   Enabling and executing the diagnostics function block
-   Retrieving EtherCAT master diagnostics by:
    -   Device ID
    -   Device Name
-   Safely accessing master diagnostic information

This pattern ensures structured and scalable EtherCAT monitoring within
a TwinCAT PLC application.
