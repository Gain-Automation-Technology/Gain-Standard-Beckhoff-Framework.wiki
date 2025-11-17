
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/InstancePath/FB_ReadInstanceName.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/InstancePath/FB_ReadInstanceName.TcPOU)

# FB_ReadInstanceName (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_ReadInstanceName {
        +p_sPath
        +s_sPathFull : T_MaxString
        +s_sInstancePath : T_MaxString
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| p_sPath | Property | T_MaxString | FB_ReadInstanceName |  |





## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_sPathFull` | `T_MaxString` |  |
| `s_sInstancePath` | `T_MaxString` |  |
| `c_nDeletePartsBackside` | `UDINT` | Delete parts to do at backside |
| `c_nDeletePartsFrontside` | `UDINT` | Delete parts to do at frontside |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sPath` | `T_MaxString` | FB_ReadInstanceName |  |

