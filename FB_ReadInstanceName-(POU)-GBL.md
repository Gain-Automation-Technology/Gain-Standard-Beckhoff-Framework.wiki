
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_ReadInstanceName (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/InstancePath/FB_ReadInstanceName.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/InstancePath/FB_ReadInstanceName.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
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

