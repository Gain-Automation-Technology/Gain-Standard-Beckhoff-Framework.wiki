# CM_MotorVFD_Lenze_i5xx (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/CM_MotorVFD_Lenze_i5xx.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/CM_MotorVFD_Lenze_i5xx.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_MotorVFD_Lenze_i5xx {
        +m_Jog()
        +m_ReadParameters()
        +m_StartFwd()
        +m_StartRev()
        +m_WriteParameters()
        +m_AddHmi(): BOOL
        +p_bStaReady
        +p_itfConfig
        +p_itfStatistics
    }

    class CM_MotorVFD_Base {
    }

    CM_MotorVFD_Lenze_i5xx --|> CM_MotorVFD_Base : extends

    class ITF_CM_MotorVFD_Lenze_i5xx {
        <<interface>>
    }

    CM_MotorVFD_Lenze_i5xx ..|> ITF_CM_MotorVFD_Lenze_i5xx : implements
```

## Relationships

### Inheritance/Extension

- Extends: [CM_MotorVFD_Base](CM_MotorVFD_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_MotorVFD_Lenze_i5xx`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` |`ITF_CM_MotorVFD_Lenze_i5xx_Config`| `s_fbConfig` | Config |
| `s_fbConfig` |`FB_CM_MotorVFD_Lenze_i5xx_Config`| `` | Configuration struct as an function block |
| `s_stDeviceState` |`ST_EcSlaveState`| `` | Communication with drive |
| `s_tonCommTimeout` |`TON`| `` |  |
| `s_bStaCommOk` |`BOOL`| `FALSE` |  |
| `s_bStaDriveInitDone` |`BOOL`| `FALSE` |  |
| `s_bStaSlaveStateFault` |`BOOL`| `` |  |
| `s_nActSlaveStateFault_ID` |`UDINT`| `` |  |
| `s_nIndex` |`INT`| `` |  |
| `s_fbVelocityScaling` |`FB_Scale`| `` |  |
| `s_bStaReady` |`BOOL`| `` | Status bit - Ready (drive ready and (drive)init done); |
| `s_bStaDriveError` |`BOOL`| `` | Status bit - Error |
| `s_bStaDriveWarning` |`BOOL`| `` | Status bit - Warning |
| `s_bStaDriveReady` |`BOOL`| `` | Status bit - DriveReady |
| `s_bStaDriveEnabled` |`BOOL`| `` | Status bit - Enabled |
| `s_bStaQuickStopActive` |`BOOL`| `` | Status bit - Quick Stop Active |
| `s_bStaSafeTorqueOff` |`BOOL`| `` | Status bit - Safe torque off (TRUE is inverter disabled) |
| `s_bCmdEnableDrive` |`BOOL`| `` | Control bit - Enable drive |
| `s_bCmdResetDrive` |`BOOL`| `` | Control bit - Reset |
| `s_itfStatistics` |`ITF_CM_MotorVFD_Lenze_i5xx_Statistics`| `s_fbStatistics` | Statistics |
| `s_fbStatistics` |`FB_CM_MotorVFD_Lenze_i5xx_Statistics`| `` |  |
| `s_fbAlmDriveError` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmDriveWarning` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmCommFault` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmSlaveStateFault` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmDriveInitFault` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmParamReadFault` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmParamWriteFault` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmParamRangeFault` |`FB_AlarmHandler`| `` | Warning |
| `s_fbAlmDriveNotReady` |`FB_AlarmHandler`| `` |  |


## Methods

<details>
<summary><strong>_m_Alarms</strong></summary>

Monitor alarm conditions

</details>

<details>
<summary><strong>_m_DriveInit</strong></summary>

Method to initialise the drive and write default parameters

</details>

<details>
<summary><strong>_m_DriveReset</strong></summary>

Method to reset drive errors
Returns TRUE if Drive is reset and Sequence step is Ready.

</details>

<details>
<summary><strong>_m_FactoryReset</strong></summary>

Method to perform a factory reset on the Lenze i5x.
Returns TRUE if factory reset is performed.

</details>

<details>
<summary><strong>_m_GetComState</strong></summary>

Method to check the communication state.
Returns TRUE if link status of EhterCAT slave device is OK and master is in operational state.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `q_stStaDevice` | `ST_EcSlaveState` | OUTPUT |  |

</details>

<details>
<summary><strong>_m_Init</strong></summary>

Module initialization, set initial data.

</details>

<details>
<summary><strong>_m_InitInterfaces</strong> → BOOL;</summary>

Module initialization, set config interface.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfConfig` | `ITF_Base_Config` | INPUT |  |
| `i_itfStatistics` | `ITF_Base_Statistics` | INPUT |  |

#### Returns
**BOOL;**

</details>

<details>
<summary><strong>_m_Inputs</strong></summary>

Read hardware and module inputs. If applicable, apply filtering, scaling and/or conversion to local variables.

</details>

<details>
<summary><strong>_m_Logic</strong></summary>

Handle the internal logic of the control module.

</details>

<details>
<summary><strong>_m_Outputs</strong></summary>

Set hardware and module outputs.

</details>

<details>
<summary><strong>_m_SaveParameters</strong></summary>

Method to save the servicedata on the Lenze i5x. 
Return TRUE when parameter is saved.

</details>

<details>
<summary><strong>_m_SDOread</strong></summary>

Retreive a single parameter from CANopen over EtherCAT device.
Continuously calling will repeatedly update the value.
Returns TRUE if reading is done.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `iq_stParameter` | `ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject` | INOUT |  |

</details>

<details>
<summary><strong>_m_SDOwrite</strong></summary>

Write a single parameter to CANopen over EtherCAT device.
Returns TRUE when writing is done.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_stParameter` | `ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject` | INPUT |  |

</details>

<details>
<summary><strong>_m_States</strong></summary>

Set statusses of the control module.

</details>

<details>
<summary><strong>m_Jog</strong></summary>

Method to jog the motor, should be actively called to keep jogging.
Stops immediately when no longer called. 
Returns TRUE if motor is running at wanted speed AND in the wanted direction

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdFast` | `BOOL` | INPUT |  |
| `i_bCmdReverse` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_ReadParameters</strong></summary>

Method to retrieve all configured servicedata parameters from inverter. 
Items will be saved in rDrivePar.
Returns TRUE if parameters are read.

</details>

<details>
<summary><strong>m_StartFwd</strong></summary>

Method to move the motor. Call once to start, use M_Halt to stop.
Returns TRUE if motor is running at wanted speed AND in the wanted direction (Forward).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fCfgSpeed` | `LREAL` | INPUT |  |

</details>

<details>
<summary><strong>m_StartRev</strong></summary>

Method to, if allowed, reverse the motor. Call once to start, use M_Halt to stop.
Returns TRUE if motor is running AT wanted speed AND in the wanted direction (Reverse).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fCfgSpeed` | `LREAL` | INPUT |  |

</details>

<details>
<summary><strong>m_WriteParameters</strong></summary>

Method to Load all configured servicedata parameters to the inverter and give the command to store them. 
Items will be retrieved FROM stServiceData.astParameter[x].rLocalPar.
Returns TRUE if parameters are written or has failed to write all parameters.

</details>

## Properties

<details>
<summary><strong>p_bStaReady</strong></summary>

```st
PROPERTY p_bStaReady
```

</details>

<details>
<summary><strong>p_itfConfig</strong></summary>

```st
PROPERTY p_itfConfig
```

</details>

<details>
<summary><strong>p_itfStatistics</strong></summary>

```st
PROPERTY p_itfStatistics
```

</details>

