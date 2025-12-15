
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_FB_LoggerToRemote (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_LoggerToRemote.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_LoggerToRemote.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_FB_LoggerToRemote {
        <<interface>>
        +p_nId : UDINT
        +p_nIdReaded : UDINT
        +p_stLogData : ST_FB_LoggerToRemote
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_LoggerToRemote:::interfaceClass
```

## Properties

<details>
<summary><strong>p_nId</strong> : UDINT</summary>

Data readed by remote response

```st
PROPERTY p_nId : UDINT
```

**Access:** Read

</details>

<details>
<summary><strong>p_nIdReaded</strong> : UDINT</summary>

Data readed by remote response

```st
PROPERTY p_nIdReaded : UDINT
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_stLogData</strong> : <a href="ST_FB_LoggerToRemote-%28DUT%29-GSBF_Common">ST_FB_LoggerToRemote</a></summary>

Data that can be readed by remote

```st
PROPERTY p_stLogData : ST_FB_LoggerToRemote
```

**Access:** Read/Write

</details>

