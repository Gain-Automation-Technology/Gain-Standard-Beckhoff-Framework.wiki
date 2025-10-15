# FB_ReadInstanceName (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/InstancePath/FB_ReadInstanceName.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/InstancePath/FB_ReadInstanceName.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_ReadInstanceName {
        -c_nDeletePartsBackside: UDINT
        -c_nDeletePartsFrontside: UDINT
        +p_sPath
    }
```



## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_sPathFull` |`T_MaxString`| `` |  |
| `s_sInstancePath` |`T_MaxString`| `` |  |
| `c_nDeletePartsBackside` |`UDINT`| `1` | Delete parts to do at backside |
| `c_nDeletePartsFrontside` |`UDINT`| `2` | Delete parts to do at frontside |


## Methods

<details>
<summary><strong>_m_GetPathNames</strong> → BOOL</summary>

Get path names

#### Returns
**BOOL**

</details>

## Properties

<details>
<summary><strong>p_sPath</strong></summary>

```st
PROPERTY p_sPath : = &#39;call&#39;}
```

</details>

