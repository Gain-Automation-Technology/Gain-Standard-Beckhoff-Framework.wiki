
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Convertors/AMSNETID_TO_T_AmsNetID.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Convertors/AMSNETID_TO_T_AmsNetID.TcPOU)


# AMSNETID_TO_T_AmsNetID (FUNCTION)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)

/Converts datatype AMSNETID to datatype T_AmsNetID.
/The variable of this type is a array of bytes containing the AMS network identifier. The address bytes are represented in network byte order. E.g. '127.16.17.3.1.1' is represented as:
/byte[0] = 127
/byte[1] = 16
/byte[2] = 17
/byte[3] = 3
/byte[4] = 1
/byte[5] = 1
/Return value is an T_AmsNetID

## Class Diagram
```mermaid
classDiagram
    class AMSNETID_TO_T_AmsNetID {
        +i_stAmsNetID : AMSNETID
    }
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_stAmsNetID` | `AMSNETID` |  | / AMS NET ID. For example '5.86.218.150.2.3'. |










