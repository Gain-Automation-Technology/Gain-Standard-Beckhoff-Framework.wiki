
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base.TcPOU)

# CM_Encoder_Base (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_Encoder_Base {
        +m_AddAddOn()
        +m_CalculateBiasOffset()
        +m_FastTask()
        +m_Main()
        +m_NCReadParam()
        +m_NCWriteBoolParam()
        +m_NCWriteParam()
        +m_ResetCalibration()
        +m_SetHomed()
        +m_SetPosition()
        +m_setServoCommandError()
        +m_UpdateAxisState()
        +m_WritePositionBias()
        +m_AddHmi() : FB_CM_Base
        +p_anActiveCamTables
        +p_astCamtableState
        +p_bStaHomed
        +p_bStaReady
        +p_fStaActAcc
        +p_fStaActPos
        +p_fStaActSpeed
        +p_fStaActTorque
        +p_fStaModuloActPos
        +p_nStaModuloActTurns
        +p_nStaNCErrorCode
        +p_pIQAxis
        +p_rstAxisParameterSet
        +p_rstAxisRef
        +p_rstAxisStatus
        +p_stNcToPlc
        +p_bAlwManualCtrl : FB_CM_Base
        +p_bStaEnable : FB_CM_Base
        +p_eAlarmState : FB_CM_Base
        +p_itfAlarmCollector : FB_CM_Base
        +p_sInstancePath : FB_Base
        +s_stParameterSet : ST_AxisParameterSet
        +s_bHomed : BOOL
        +s_fSetReferencePosPrev : LREAL
        +s_nNCError : UDINT
        +s_aitfAddOn : ARRAY[1..10] OF ITF_CM_ServoAddOn
        +s_nNrOffAddons : INT
        +s_itfConfigEncoder_Base : ITF_CM_Encoder_Base_Config
        +s_fbConfigEncoder_Base : FB_CM_Encoder_Base_Config
        +s_itfStatisticsEncoder_Base : ITF_CM_Base_Statistics
        +s_fbStatisticsEncoder_Base : FB_CM_Base_Statistics
        +s_itfAlarmsEncoder_Base : ITF_CM_Encoder_Base_Alarms
        +s_fbAlarmsEncoder_Base : FB_CM_Encoder_Base_Alarms
        +s_fbReset : MC_Reset
        +s_fbSetPosition : MC_SetPosition
        +s_fbHome : MC_Home
        +s_fbReadParam : MC_ReadParameter
        +s_fbReadParamSet : MC_ReadParameterSet
        +s_fbWriteParam : MC_WriteParameter
        +s_fbWriteBoolParam : MC_WriteBoolParameter
        +s_stAxisParam : ST_AxisParameterSet
    }

    class FB_CM_Base {
    }

    CM_Encoder_Base --|> FB_CM_Base : extends

    class ITF_CM_Encoder_Base {
        <<interface>>
    }

    CM_Encoder_Base ..|> ITF_CM_Encoder_Base : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_AddAddOn | Method |  | CM_Encoder_Base | Add AddOn (I_CM_ServoAddOn) |
| [m_AddHmi](ITF_Hmi_Base-%28ITF%29-GSBF_Common) | Method | ITF_Hmi_Base | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Method to add HMI. Returns TRUE if HMI is added. |
| m_CalculateBiasOffset | Method |  | CM_Encoder_Base | Calibrate the axis  Returns TRUE when calculation is ready. |
| m_FastTask | Method |  | CM_Encoder_Base | Call all the fast task function blocks inside this method.  Returns TRUE when method is called |
| m_Main | Method |  | CM_Encoder_Base | Main method of the Control Module |
| m_NCReadParam | Method |  | CM_Encoder_Base | Reads the parameter indicated by the parameter number. Uses the Beckhoff library function MC_ReadParameter Returns TRUE when parameter is read. |
| m_NCWriteBoolParam | Method |  | CM_Encoder_Base | Writes the value given as input to the BOOL-parameter indicated by the parameter number. Uses the Beckhoff library function MC_WriteBoolParameter Returns TRUE when BOOL parameter is written. |
| m_NCWriteParam | Method |  | CM_Encoder_Base | Writes the value given as input to the parameter indicated by the parameter number. Uses the Beckhoff library function MC_WriteParameter Returns TRUE when parameter is written. |
| m_ResetCalibration | Method |  | CM_Encoder_Base | Reset the reference without performing any motion or changing the position. Uses the Beckhoff library function MC_Home Returns TRUE when calibration/reference is reset. |
| m_SetHomed | Method |  | CM_Encoder_Base | Set the reference without performing any motion or changing position. Uses the Beckhoff library function MC_Home  Returns TRUE if reference is set. |
| m_SetPosition | Method |  | CM_Encoder_Base | Set the actual Position with i_fPosition. Uses the Beckhoff library function MC_SetPosition Returns TRUE if actual position is set with i_fPosition |
| m_UpdateAxisState | Method |  | CM_Encoder_Base | Update the axis state. |
| m_WritePositionBias | Method |  | CM_Encoder_Base | Write position bias.  Uses the Beckhoff library function MC_Home. Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.  Returns TRUE if servo is referenced AND ready to move. |
| m_setServoCommandError | Method |  | CM_Encoder_Base | Set servo command error |
| p_anActiveCamTables | Property | ARRAY [0..7] OF UINT | CM_Encoder_Base | // Active cam tables |
| p_astCamtableState | Property | ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE | CM_Encoder_Base | Couple state of each active cam table |
| p_bAlwManualCtrl | Property | bool | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Allow Manual Control'  status |
| p_bStaEnable | Property | BOOL | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Enabled'  status |
| p_bStaHomed | Property | BOOL | CM_Encoder_Base | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| p_bStaReady | Property | BOOL | CM_Encoder_Base | Get status servo is ready to move |
| [p_eAlarmState](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Property | E_Alarm_Severity | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Highest active alarm state |
| p_fStaActAcc | Property | LREAL | CM_Encoder_Base | Get actual acceleration |
| p_fStaActPos | Property | LREAL | CM_Encoder_Base | Get actual position |
| p_fStaActSpeed | Property | LREAL | CM_Encoder_Base | Get actual velocity |
| p_fStaActTorque | Property | LREAL | CM_Encoder_Base | Get fActualTorque |
| p_fStaModuloActPos | Property | LREAL | CM_Encoder_Base | Get actual position modulo |
| [p_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Property | ITF_AlarmCollector | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Status of the Alarm Collector |
| p_nStaModuloActTurns | Property | DINT | CM_Encoder_Base | Get turns modulo |
| p_nStaNCErrorCode | Property | UDINT | CM_Encoder_Base | Get s_nNCError |
| p_pIQAxis | Property | POINTER TO AXIS_REF | CM_Encoder_Base |  |
| p_rstAxisParameterSet | Property | REFERENCE TO ST_AxisParameterSet | CM_Encoder_Base | Get reference of s_stParameterSet |
| p_rstAxisRef | Property | REFERENCE TO AXIS_REF | CM_Encoder_Base | Get reference of IQ_Axis |
| p_rstAxisStatus | Property | REFERENCE TO ST_AxisStatus | CM_Encoder_Base | Get reference of IQ_Axis.Status |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_stNcToPlc | Property | NCTOPLC_AXIS_REF | CM_Encoder_Base | Get values of NCTOPLC |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `IQ_Axis` | `AXIS_REF` | Axis data |
| `s_stParameterSet` | `ST_AxisParameterSet` |  |
| `s_bHomed` | `BOOL` | Axis homed |
| `s_fSetReferencePosPrev` | `LREAL` | Previous reference position |
| `s_nNCError` | `UDINT` | Actual error of NC |
| `s_aitfAddOn` | [ARRAY[1..10] OF ITF_CM_ServoAddOn](ITF_CM_ServoAddOn-%28ITF%29-GSBF_Common) | Coupled addons |
| `s_nNrOffAddons` | `INT` |  |
| `s_itfConfigEncoder_Base` | [ITF_CM_Encoder_Base_Config](ITF_CM_Encoder_Base_Config-%28ITF%29-GSBF_Common) | Configuration struct as an interface |
| `s_fbConfigEncoder_Base` | [FB_CM_Encoder_Base_Config](FB_CM_Encoder_Base_Config-%28POU%29-GSBF_Common) |  |
| `s_itfStatisticsEncoder_Base` | [ITF_CM_Base_Statistics](ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common) | Statistics |
| `s_fbStatisticsEncoder_Base` | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GSBF_Common) |  |
| `s_itfAlarmsEncoder_Base` | [ITF_CM_Encoder_Base_Alarms](ITF_CM_Encoder_Base_Alarms-%28ITF%29-GSBF_Common) |  |
| `s_fbAlarmsEncoder_Base` | [FB_CM_Encoder_Base_Alarms](FB_CM_Encoder_Base_Alarms-%28POU%29-GSBF_Common) |  |
| `s_fbReset` | `MC_Reset` |  |
| `s_fbSetPosition` | `MC_SetPosition` |  |
| `s_fbHome` | `MC_Home` |  |
| `s_fbReadParam` | `MC_ReadParameter` |  |
| `s_fbReadParamSet` | `MC_ReadParameterSet` |  |
| `s_fbWriteParam` | `MC_WriteParameter` |  |
| `s_fbWriteBoolParam` | `MC_WriteBoolParameter` |  |
| `s_stAxisParam` | `ST_AxisParameterSet` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_anActiveCamTables` | `ARRAY [0..7] OF UINT` | CM_Encoder_Base | // Active cam tables |
| `p_astCamtableState` | `ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE` | CM_Encoder_Base | Couple state of each active cam table |
| `p_bStaHomed` | `BOOL` | CM_Encoder_Base | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| `p_bStaReady` | `BOOL` | CM_Encoder_Base | Get status servo is ready to move |
| `p_fStaActAcc` | `LREAL` | CM_Encoder_Base | Get actual acceleration |
| `p_fStaActPos` | `LREAL` | CM_Encoder_Base | Get actual position |
| `p_fStaActSpeed` | `LREAL` | CM_Encoder_Base | Get actual velocity |
| `p_fStaActTorque` | `LREAL` | CM_Encoder_Base | Get fActualTorque |
| `p_fStaModuloActPos` | `LREAL` | CM_Encoder_Base | Get actual position modulo |
| `p_nStaModuloActTurns` | `DINT` | CM_Encoder_Base | Get turns modulo |
| `p_nStaNCErrorCode` | `UDINT` | CM_Encoder_Base | Get s_nNCError |
| `p_pIQAxis` | `POINTER TO AXIS_REF` | CM_Encoder_Base |  |
| `p_rstAxisParameterSet` | `REFERENCE TO ST_AxisParameterSet` | CM_Encoder_Base | Get reference of s_stParameterSet |
| `p_rstAxisRef` | `REFERENCE TO AXIS_REF` | CM_Encoder_Base | Get reference of IQ_Axis |
| `p_rstAxisStatus` | `REFERENCE TO ST_AxisStatus` | CM_Encoder_Base | Get reference of IQ_Axis.Status |
| `p_stNcToPlc` | `NCTOPLC_AXIS_REF` | CM_Encoder_Base | Get values of NCTOPLC |
| `p_bAlwManualCtrl` | `bool` | FB_CM_Base | Get 'Allow Manual Control'  status |
| `p_bStaEnable` | `BOOL` | FB_CM_Base | Get 'Enabled'  status |
| `p_eAlarmState` | `E_Alarm_Severity` | FB_CM_Base | Highest active alarm state |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_AddAddOn</strong></summary>

Add AddOn (I_CM_ServoAddOn)
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | `ITF_CM_ServoAddOn` | INPUT |  |
</details>
<details>
<summary><strong>m_CalculateBiasOffset</strong></summary>

Calibrate the axis 
Returns TRUE when calculation is ready.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `q_fStaBiasOffset` | `LREAL` | OUTPUT |  |
</details>
<details>
<summary><strong>m_FastTask</strong></summary>

Call all the fast task function blocks inside this method. 
Returns TRUE when method is called
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the Control Module
</details>
<details>
<summary><strong>m_NCReadParam</strong></summary>

Reads the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_ReadParameter
Returns TRUE when parameter is read.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `q_fValue` | `LREAL` | OUTPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |
</details>
<details>
<summary><strong>m_NCWriteBoolParam</strong></summary>

Writes the value given as input to the BOOL-parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteBoolParameter
Returns TRUE when BOOL parameter is written.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `i_bParaBoolValue` | `BOOL` | INPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |
</details>
<details>
<summary><strong>m_NCWriteParam</strong></summary>

Writes the value given as input to the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteParameter
Returns TRUE when parameter is written.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `i_nParaLRealValue` | `LREAL` | INPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |
</details>
<details>
<summary><strong>m_ResetCalibration</strong></summary>

Reset the reference without performing any motion or changing the position.
Uses the Beckhoff library function MC_Home
Returns TRUE when calibration/reference is reset.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_SetHomed</strong></summary>

Set the reference without performing any motion or changing position.
Uses the Beckhoff library function MC_Home
 Returns TRUE if reference is set.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_SetPosition</strong></summary>

Set the actual Position with i_fPosition.
Uses the Beckhoff library function MC_SetPosition
Returns TRUE if actual position is set with i_fPosition
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fPosition` | `LREAL` | INPUT |  |
| `i_bMode` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_setServoCommandError</strong></summary>

Set servo command error
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sMessage` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_UpdateAxisState</strong></summary>

Update the axis state.
</details>
<details>
<summary><strong>m_WritePositionBias</strong></summary>

Write position bias. 
Uses the Beckhoff library function MC_Home.
Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.

Returns TRUE if servo is referenced AND ready to move.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_bForceReference` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_AddHmi <em>(inherited from <a href="FB_CM_Base-%28POU%29-GSBF_Common">FB_CM_Base</a>)</em></strong> → <a href="ITF_Hmi_Base-%28ITF%29-GSBF_Common">ITF_Hmi_Base</a></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT |  |
#### Returns
**ITF_Hmi_Base**
</details>
