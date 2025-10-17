[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Convertors/AMSNETID_TO_T_AmsNetID.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Convertors/AMSNETID_TO_T_AmsNetID.TcPOU)

# AMSNETID_TO_T_AmsNetID (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class AMSNETID_TO_T_AmsNetID {
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |

## Description

/Converts datatype AMSNETID to datatype T_AmsNetID.
/The variable of this type is a array of bytes containing the AMS network identifier. The address bytes are represented in network byte order. E.g. '127.16.17.3.1.1' is represented as:
/byte[0] = 127
/byte[1] = 16
/byte[2] = 17
/byte[3] = 3
/byte[4] = 1
/byte[5] = 1
/Return value is an T_AmsNetID

## Declaration

```st
///Converts datatype AMSNETID to datatype T_AmsNetID.
///The variable of this type is a array of bytes containing the AMS network identifier. The address bytes are represented in network byte order. E.g. '127.16.17.3.1.1' is represented as:
///byte[0] = 127
///byte[1] = 16
///byte[2] = 17
///byte[3] = 3
///byte[4] = 1
///byte[5] = 1
///Return value is an T_AmsNetID
FUNCTION AMSNETID_TO_T_AmsNetID : T_AmsNetID
VAR_INPUT
	/// AMS NET ID. For example '5.86.218.150.2.3'.
	i_stAmsNetID: AMSNETID;
END_VAR
VAR
	s_sAmsNetID: T_AmsNetID;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stAmsNetID` | `AMSNETID` | `` | / AMS NET ID. For example '5.86.218.150.2.3'. |
| `s_sAmsNetID` | `T_AmsNetID` | `` |  |
