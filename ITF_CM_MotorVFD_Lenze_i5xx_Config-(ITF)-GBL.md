
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# ITF_CM_MotorVFD_Lenze_i5xx_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/ITF_CM_MotorVFD_Lenze_i5xx_Config.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/ITF_CM_MotorVFD_Lenze_i5xx_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD_Lenze_i5xx_Config {
        <<interface>>
        +p_fCfgvelocityScaling_HmiMax : LREAL
        +p_fCfgvelocityScaling_HmiMin : LREAL
        +p_fCfgvelocityScaling_RpmMax : LREAL
        +p_fCfgvelocityScaling_RpmMin : LREAL
        +p_rastCfgDriveParameters : REFERENCE TO ARRAY[0..Param_Machine.c_nCmMotorVfdLenzeI5xx_NrOfDriveParams - 1] OF ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject
        +p_rastCfgMotorParameter : REFERENCE TO ARRAY[0..Param_Machine.c_nCmMotorVfdLenzeI5xx_NrOfMotorParams - 1] OF ST_CM_MotorVFD_Lenze_i5xx_Parameter
        +p_rstCfgAlmCommFault : REFERENCE TO ST_AlarmHandler_Config
        +p_rstCfgAlmDriveError : REFERENCE TO ST_AlarmHandler_Config
        +p_rstCfgAlmDriveInitFault : REFERENCE TO ST_AlarmHandler_Config
        +p_rstCfgAlmDriveNotReady : REFERENCE TO ST_AlarmHandler_Config
        +p_rstCfgAlmDriveWarning : REFERENCE TO ST_AlarmHandler_Config
        +p_rstCfgAlmParamRangeFault : REFERENCE TO ST_AlarmHandler_Config
        +p_rstCfgAlmParamReadFault : REFERENCE TO ST_AlarmHandler_Config
        +p_rstCfgAlmParamWriteFault : REFERENCE TO ST_AlarmHandler_Config
        +p_rstCfgAlmSlaveStateFault : REFERENCE TO ST_AlarmHandler_Config
        +p_tmCfgDriveStartUpTime : TIME
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD_Lenze_i5xx_Config interfaceClass
```

## Properties

<details>
<summary><strong>p_fCfgvelocityScaling_HmiMax</strong> : LREAL</summary>

```st
PROPERTY p_fCfgvelocityScaling_HmiMax : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fCfgvelocityScaling_HmiMin</strong> : LREAL</summary>

```st
PROPERTY p_fCfgvelocityScaling_HmiMin : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fCfgvelocityScaling_RpmMax</strong> : LREAL</summary>

```st
PROPERTY p_fCfgvelocityScaling_RpmMax : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fCfgvelocityScaling_RpmMin</strong> : LREAL</summary>

```st
PROPERTY p_fCfgvelocityScaling_RpmMin : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_rastCfgDriveParameters</strong> : <a href="ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject-%28DUT%29-GBL">REFERENCE TO ARRAY[0..Param_Machine.c_nCmMotorVfdLenzeI5xx_NrOfDriveParams - 1] OF ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject</a></summary>

```st
PROPERTY p_rastCfgDriveParameters : REFERENCE TO ARRAY[0..Param_Machine.c_nCmMotorVfdLenzeI5xx_NrOfDriveParams - 1] OF ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject
```

**Access:** Read

</details>

<details>
<summary><strong>p_rastCfgMotorParameter</strong> : <a href="ST_CM_MotorVFD_Lenze_i5xx_Parameter-%28DUT%29-GBL">REFERENCE TO ARRAY[0..Param_Machine.c_nCmMotorVfdLenzeI5xx_NrOfMotorParams - 1] OF ST_CM_MotorVFD_Lenze_i5xx_Parameter</a></summary>

```st
PROPERTY p_rastCfgMotorParameter : REFERENCE TO ARRAY[0..Param_Machine.c_nCmMotorVfdLenzeI5xx_NrOfMotorParams - 1] OF ST_CM_MotorVFD_Lenze_i5xx_Parameter
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstCfgAlmCommFault</strong> : REFERENCE TO ST_AlarmHandler_Config</summary>

```st
PROPERTY p_rstCfgAlmCommFault : REFERENCE TO ST_AlarmHandler_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstCfgAlmDriveError</strong> : REFERENCE TO ST_AlarmHandler_Config</summary>

```st
PROPERTY p_rstCfgAlmDriveError : REFERENCE TO ST_AlarmHandler_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstCfgAlmDriveInitFault</strong> : REFERENCE TO ST_AlarmHandler_Config</summary>

```st
PROPERTY p_rstCfgAlmDriveInitFault : REFERENCE TO ST_AlarmHandler_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstCfgAlmDriveNotReady</strong> : REFERENCE TO ST_AlarmHandler_Config</summary>

```st
PROPERTY p_rstCfgAlmDriveNotReady : REFERENCE TO ST_AlarmHandler_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstCfgAlmDriveWarning</strong> : REFERENCE TO ST_AlarmHandler_Config</summary>

```st
PROPERTY p_rstCfgAlmDriveWarning : REFERENCE TO ST_AlarmHandler_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstCfgAlmParamRangeFault</strong> : REFERENCE TO ST_AlarmHandler_Config</summary>

```st
PROPERTY p_rstCfgAlmParamRangeFault : REFERENCE TO ST_AlarmHandler_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstCfgAlmParamReadFault</strong> : REFERENCE TO ST_AlarmHandler_Config</summary>

```st
PROPERTY p_rstCfgAlmParamReadFault : REFERENCE TO ST_AlarmHandler_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstCfgAlmParamWriteFault</strong> : REFERENCE TO ST_AlarmHandler_Config</summary>

```st
PROPERTY p_rstCfgAlmParamWriteFault : REFERENCE TO ST_AlarmHandler_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstCfgAlmSlaveStateFault</strong> : REFERENCE TO ST_AlarmHandler_Config</summary>

```st
PROPERTY p_rstCfgAlmSlaveStateFault : REFERENCE TO ST_AlarmHandler_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_tmCfgDriveStartUpTime</strong> : TIME</summary>

```st
PROPERTY p_tmCfgDriveStartUpTime : TIME
```

**Access:** Read/Write

</details>

