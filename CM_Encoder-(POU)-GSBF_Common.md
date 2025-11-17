
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder/CM_Encoder.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder/CM_Encoder.TcPOU)

# CM_Encoder (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_Encoder {
        +m_AddAddOn() : CM_Encoder_Base
        +m_CalculateBiasOffset() : CM_Encoder_Base
        +m_FastTask() : CM_Encoder_Base
        +m_Main() : CM_Encoder_Base
        +m_NCReadParam() : CM_Encoder_Base
        +m_NCWriteBoolParam() : CM_Encoder_Base
        +m_NCWriteParam() : CM_Encoder_Base
        +m_ResetCalibration() : CM_Encoder_Base
        +m_SetHomed() : CM_Encoder_Base
        +m_SetPosition() : CM_Encoder_Base
        +m_setServoCommandError() : CM_Encoder_Base
        +m_UpdateAxisState() : CM_Encoder_Base
        +m_WritePositionBias() : CM_Encoder_Base
        +m_AddHmi() : FB_CM_Base
        +p_itfAlarms
        +p_itfConfig
        +p_itfHardware
        +p_itfStatistics
        +p_anActiveCamTables : CM_Encoder_Base
        +p_astCamtableState : CM_Encoder_Base
        +p_bStaHomed : CM_Encoder_Base
        +p_bStaReady : CM_Encoder_Base
        +p_fStaActAcc : CM_Encoder_Base
        +p_fStaActPos : CM_Encoder_Base
        +p_fStaActSpeed : CM_Encoder_Base
        +p_fStaActTorque : CM_Encoder_Base
        +p_fStaModuloActPos : CM_Encoder_Base
        +p_nStaModuloActTurns : CM_Encoder_Base
        +p_nStaNCErrorCode : CM_Encoder_Base
        +p_pIQAxis : CM_Encoder_Base
        +p_rstAxisParameterSet : CM_Encoder_Base
        +p_rstAxisRef : CM_Encoder_Base
        +p_rstAxisStatus : CM_Encoder_Base
        +p_stNcToPlc : CM_Encoder_Base
        +p_bAlwManualCtrl : FB_CM_Base
        +p_bStaEnable : FB_CM_Base
        +p_eAlarmState : FB_CM_Base
        +p_itfAlarmCollector : FB_CM_Base
        +p_sInstancePath : FB_Base
        +s_itfConfig : ITF_CM_Encoder_Config
        +s_fbConfig : FB_CM_Encoder_Config
        +s_itfStatistics : ITF_CM_Base_Statistics
        +s_fbStatistics : FB_CM_Base_Statistics
        +s_itfAlarms : ITF_CM_Encoder_Alarms
        +s_fbAlarms : FB_CM_Encoder_Alarms
        +s_fbHardware : FB_CM_Encoder_Hardware
    }

    class CM_Encoder_Base {
    }

    CM_Encoder --|> CM_Encoder_Base : extends

    class ITF_CM_Encoder {
        <<interface>>
    }

    CM_Encoder ..|> ITF_CM_Encoder : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [m_AddAddOn](ITF_CM_ServoAddOn-%28ITF%29-GSBF_Common) | Method | ITF_CM_ServoAddOn | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Add AddOn (I_CM_ServoAddOn) |
| [m_AddHmi](ITF_Hmi_Base-%28ITF%29-GSBF_Common) | Method | ITF_Hmi_Base | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Method to add HMI. Returns TRUE if HMI is added. |
| m_CalculateBiasOffset | Method | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Calibrate the axis  Returns TRUE when calculation is ready. |
| m_FastTask | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Call all the fast task function blocks inside this method.  Returns TRUE when method is called |
| m_Main | Method | INT | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Main method of the Control Module |
| m_NCReadParam | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Reads the parameter indicated by the parameter number. Uses the Beckhoff library function MC_ReadParameter Returns TRUE when parameter is read. |
| m_NCWriteBoolParam | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Writes the value given as input to the BOOL-parameter indicated by the parameter number. Uses the Beckhoff library function MC_WriteBoolParameter Returns TRUE when BOOL parameter is written. |
| m_NCWriteParam | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Writes the value given as input to the parameter indicated by the parameter number. Uses the Beckhoff library function MC_WriteParameter Returns TRUE when parameter is written. |
| m_ResetCalibration | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Reset the reference without performing any motion or changing the position. Uses the Beckhoff library function MC_Home Returns TRUE when calibration/reference is reset. |
| m_SetHomed | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Set the reference without performing any motion or changing position. Uses the Beckhoff library function MC_Home  Returns TRUE if reference is set. |
| m_SetPosition | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Set the actual Position with i_fPosition. Uses the Beckhoff library function MC_SetPosition Returns TRUE if actual position is set with i_fPosition |
| m_UpdateAxisState | Method |  | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Update the axis state. |
| m_WritePositionBias | Method | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Write position bias.  Uses the Beckhoff library function MC_Home. Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.  Returns TRUE if servo is referenced AND ready to move. |
| m_setServoCommandError | Method |  | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Set servo command error |
| p_anActiveCamTables | Property | ARRAY [0..7] OF UINT | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | // Active cam tables |
| p_astCamtableState | Property | ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Couple state of each active cam table |
| p_bAlwManualCtrl | Property | bool | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Allow Manual Control'  status |
| p_bStaEnable | Property | BOOL | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Enabled'  status |
| p_bStaHomed | Property | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| p_bStaReady | Property | BOOL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get status servo is ready to move |
| [p_eAlarmState](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Property | E_Alarm_Severity | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Highest active alarm state |
| p_fStaActAcc | Property | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get actual acceleration |
| p_fStaActPos | Property | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get actual position |
| p_fStaActSpeed | Property | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get actual velocity |
| p_fStaActTorque | Property | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get fActualTorque |
| p_fStaModuloActPos | Property | LREAL | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get actual position modulo |
| [p_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Property | ITF_AlarmCollector | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Status of the Alarm Collector |
| [p_itfAlarms](ITF_CM_Encoder_Alarms-%28ITF%29-GSBF_Common) | Property | ITF_CM_Encoder_Alarms | CM_Encoder | Gets the interface to the alarms |
| [p_itfConfig](ITF_CM_Encoder_Config-%28ITF%29-GSBF_Common) | Property | ITF_CM_Encoder_Config | CM_Encoder | Gets the interface to the configuration |
| [p_itfHardware](ITF_CM_Encoder_Hardware-%28ITF%29-GSBF_Common) | Property | ITF_CM_Encoder_Hardware | CM_Encoder | Gets the interface to the hardware |
| [p_itfStatistics](ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common) | Property | ITF_CM_Base_Statistics | CM_Encoder | Gets the interface to the Statistics |
| p_nStaModuloActTurns | Property | DINT | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get turns modulo |
| p_nStaNCErrorCode | Property | UDINT | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get s_nNCError |
| p_pIQAxis | Property | POINTER TO AXIS_REF | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) |  |
| p_rstAxisParameterSet | Property | REFERENCE TO ST_AxisParameterSet | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get reference of s_stParameterSet |
| p_rstAxisRef | Property | REFERENCE TO AXIS_REF | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get reference of IQ_Axis |
| p_rstAxisStatus | Property | REFERENCE TO ST_AxisStatus | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get reference of IQ_Axis.Status |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_stNcToPlc | Property | NCTOPLC_AXIS_REF | [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common) | Get values of NCTOPLC |

## Relationships

### Inheritance/Extension

- Extends: [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfConfig` | [ITF_CM_Encoder_Config](ITF_CM_Encoder_Config-%28ITF%29-GSBF_Common) | Configuration struct as an interface |
| `s_fbConfig` | [FB_CM_Encoder_Config](FB_CM_Encoder_Config-%28POU%29-GSBF_Common) |  |
| `s_itfStatistics` | [ITF_CM_Base_Statistics](ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common) | Statistics |
| `s_fbStatistics` | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GSBF_Common) |  |
| `s_itfAlarms` | [ITF_CM_Encoder_Alarms](ITF_CM_Encoder_Alarms-%28ITF%29-GSBF_Common) |  |
| `s_fbAlarms` | [FB_CM_Encoder_Alarms](FB_CM_Encoder_Alarms-%28POU%29-GSBF_Common) |  |
| `s_fbHardware` | [FB_CM_Encoder_Hardware](FB_CM_Encoder_Hardware-%28POU%29-GSBF_Common) |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAlarms` | `ITF_CM_Encoder_Alarms` | CM_Encoder | Gets the interface to the alarms |
| `p_itfConfig` | `ITF_CM_Encoder_Config` | CM_Encoder | Gets the interface to the configuration |
| `p_itfHardware` | `ITF_CM_Encoder_Hardware` | CM_Encoder | Gets the interface to the hardware |
| `p_itfStatistics` | `ITF_CM_Base_Statistics` | CM_Encoder | Gets the interface to the Statistics |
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
<summary><strong>m_AddAddOn <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → <a href="ITF_CM_ServoAddOn-%28ITF%29-GSBF_Common">ITF_CM_ServoAddOn</a></summary>

Add AddOn (I_CM_ServoAddOn)
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | `ITF_CM_ServoAddOn` | INPUT |  |
#### Returns
**ITF_CM_ServoAddOn**
</details>
<details>
<summary><strong>m_CalculateBiasOffset <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → LREAL</summary>

Calibrate the axis 
Returns TRUE when calculation is ready.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `q_fStaBiasOffset` | `LREAL` | OUTPUT |  |
#### Returns
**LREAL**
</details>
<details>
<summary><strong>m_FastTask <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Call all the fast task function blocks inside this method. 
Returns TRUE when method is called
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → INT</summary>

Main method of the Control Module
#### Returns
**INT**
</details>
<details>
<summary><strong>m_NCReadParam <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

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
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_NCWriteBoolParam <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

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
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_NCWriteParam <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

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
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ResetCalibration <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Reset the reference without performing any motion or changing the position.
Uses the Beckhoff library function MC_Home
Returns TRUE when calibration/reference is reset.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_SetHomed <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Set the reference without performing any motion or changing position.
Uses the Beckhoff library function MC_Home
 Returns TRUE if reference is set.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_SetPosition <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Set the actual Position with i_fPosition.
Uses the Beckhoff library function MC_SetPosition
Returns TRUE if actual position is set with i_fPosition
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fPosition` | `LREAL` | INPUT |  |
| `i_bMode` | `BOOL` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_setServoCommandError <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong></summary>

Set servo command error
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sMessage` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_UpdateAxisState <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong></summary>

Update the axis state.
</details>
<details>
<summary><strong>m_WritePositionBias <em>(inherited from <a href="CM_Encoder_Base-%28POU%29-GSBF_Common">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Write position bias. 
Uses the Beckhoff library function MC_Home.
Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.

Returns TRUE if servo is referenced AND ready to move.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_bForceReference` | `BOOL` | INPUT |  |
#### Returns
**BOOL**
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
