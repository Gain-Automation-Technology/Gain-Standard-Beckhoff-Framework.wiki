
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder/CM_Encoder.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder/CM_Encoder.TcPOU)

# CM_Encoder (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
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
        +m_SetServoCommandError() : CM_Encoder_Base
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
| [m_AddAddOn](ITF_CM_ServoAddOn-%28ITF%29-GBL) | Method | ITF_CM_ServoAddOn | CM_Encoder_Base | Add AddOn (I_CM_ServoAddOn) |
| [m_AddHmi](ITF_Hmi_Base-%28ITF%29-GBL) | Method | ITF_Hmi_Base | FB_CM_Base | Method to add HMI. Returns TRUE if HMI is added. |
| m_CalculateBiasOffset | Method | LREAL | CM_Encoder_Base | Calibrate the axis  Returns TRUE when calculation is ready. |
| m_FastTask | Method | BOOL | CM_Encoder_Base | Call all the fast task function blocks inside this method.  Returns TRUE when method is called |
| m_Main | Method | INT | CM_Encoder_Base | Main method of the Control Module |
| m_NCReadParam | Method | BOOL | CM_Encoder_Base | Reads the parameter indicated by the parameter number. Uses the Beckhoff library function MC_ReadParameter Returns TRUE when parameter is read. |
| m_NCWriteBoolParam | Method | BOOL | CM_Encoder_Base | Writes the value given as input to the BOOL-parameter indicated by the parameter number. Uses the Beckhoff library function MC_WriteBoolParameter Returns TRUE when BOOL parameter is written. |
| m_NCWriteParam | Method | BOOL | CM_Encoder_Base | Writes the value given as input to the parameter indicated by the parameter number. Uses the Beckhoff library function MC_WriteParameter Returns TRUE when parameter is written. |
| m_ResetCalibration | Method | BOOL | CM_Encoder_Base | Reset the reference without performing any motion or changing the position. Uses the Beckhoff library function MC_Home Returns TRUE when calibration/reference is reset. |
| m_SetHomed | Method | BOOL | CM_Encoder_Base | Set the reference without performing any motion or changing position. Uses the Beckhoff library function MC_Home  Returns TRUE if reference is set. |
| m_SetPosition | Method | BOOL | CM_Encoder_Base | Set the actual Position with i_fPosition. Uses the Beckhoff library function MC_SetPosition Returns TRUE if actual position is set with i_fPosition |
| m_SetServoCommandError | Method | STRING | CM_Encoder_Base | Set Servo Command Error with i_sValue as Error value |
| m_UpdateAxisState | Method |  | CM_Encoder_Base | Update the axis state. |
| m_WritePositionBias | Method | BOOL | CM_Encoder_Base | Write position bias.  Uses the Beckhoff library function MC_Home. Write the bias (&#39;AxisEncoderOffset&#39;) from &#39;i_stConfig.fSetReferencePos)&#39; to the axis.  Returns TRUE if servo is referenced AND ready to move. |
| p_anActiveCamTables | Property | ARRAY [0..7] OF UINT | CM_Encoder_Base | // Active cam tables |
| p_astCamtableState | Property | ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE | CM_Encoder_Base | Couple state of each active cam table |
| p_bAlwManualCtrl | Property | bool | FB_CM_Base | Get &#39;Allow Manual Control&#39;  status |
| p_bStaEnable | Property | BOOL | FB_CM_Base | Get &#39;Enabled&#39;  status |
| p_bStaHomed | Property | BOOL | CM_Encoder_Base | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| p_bStaReady | Property | BOOL | CM_Encoder_Base | Get status servo is ready to move |
| [p_eAlarmState](E_Alarm_Severity-%28DUT%29-GBL) | Property | E_Alarm_Severity | FB_CM_Base | Highest active alarm state |
| p_fStaActAcc | Property | LREAL | CM_Encoder_Base | Get actual acceleration |
| p_fStaActPos | Property | LREAL | CM_Encoder_Base | Get actual position |
| p_fStaActSpeed | Property | LREAL | CM_Encoder_Base | Get actual velocity |
| p_fStaActTorque | Property | LREAL | CM_Encoder_Base | Get fActualTorque |
| p_fStaModuloActPos | Property | LREAL | CM_Encoder_Base | Get actual position modulo |
| [p_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GBL) | Property | ITF_AlarmCollector | FB_CM_Base | Status of the Alarm Collector |
| [p_itfAlarms](ITF_CM_Encoder_Alarms-%28ITF%29-GBL) | Property | ITF_CM_Encoder_Alarms | CM_Encoder | Gets the interface to the alarms |
| [p_itfConfig](ITF_CM_Encoder_Config-%28ITF%29-GBL) | Property | ITF_CM_Encoder_Config | CM_Encoder | Gets the interface to the configuration |
| [p_itfHardware](ITF_CM_Encoder_Hardware-%28ITF%29-GBL) | Property | ITF_CM_Encoder_Hardware | CM_Encoder | Gets the interface to the hardware |
| [p_itfStatistics](ITF_CM_Base_Statistics-%28ITF%29-GBL) | Property | ITF_CM_Base_Statistics | CM_Encoder | Gets the interface to the Statistics |
| p_nStaModuloActTurns | Property | DINT | CM_Encoder_Base | Get turns modulo |
| p_nStaNCErrorCode | Property | UDINT | CM_Encoder_Base | Get s_nNCError |
| p_pIQAxis | Property | POINTER TO AXIS_REF | CM_Encoder_Base |  |
| p_rstAxisParameterSet | Property | REFERENCE TO ST_AxisParameterSet | CM_Encoder_Base | Get reference of s_stParameterSet |
| p_rstAxisRef | Property | REFERENCE TO AXIS_REF | CM_Encoder_Base | Get reference of IQ_Axis |
| p_rstAxisStatus | Property | REFERENCE TO ST_AxisStatus | CM_Encoder_Base | Get reference of IQ_Axis.Status |
| p_sInstancePath | Property | T_MaxString | FB_Base |  |
| p_stNcToPlc | Property | NCTOPLC_AXIS_REF | CM_Encoder_Base | Get values of NCTOPLC |

## Relationships

### Inheritance/Extension

- Extends: [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>[m_AddAddOn](ITF_CM_ServoAddOn-%28ITF%29-GBL) <em>(inherited from CM_Encoder_Base)</em></strong> → ITF_CM_ServoAddOn</summary>

Add AddOn (I_CM_ServoAddOn)
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | `ITF_CM_ServoAddOn` | INPUT |  |
#### Returns
**ITF_CM_ServoAddOn**
</details>
<details>
<summary><strong>m_CalculateBiasOffset <em>(inherited from CM_Encoder_Base)</em></strong> → LREAL</summary>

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
<summary><strong>m_FastTask <em>(inherited from CM_Encoder_Base)</em></strong> → BOOL</summary>

Call all the fast task function blocks inside this method. 
Returns TRUE when method is called
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main <em>(inherited from CM_Encoder_Base)</em></strong> → INT</summary>

Main method of the Control Module
#### Returns
**INT**
</details>
<details>
<summary><strong>m_NCReadParam <em>(inherited from CM_Encoder_Base)</em></strong> → BOOL</summary>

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
<summary><strong>m_NCWriteBoolParam <em>(inherited from CM_Encoder_Base)</em></strong> → BOOL</summary>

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
<summary><strong>m_NCWriteParam <em>(inherited from CM_Encoder_Base)</em></strong> → BOOL</summary>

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
<summary><strong>m_ResetCalibration <em>(inherited from CM_Encoder_Base)</em></strong> → BOOL</summary>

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
<summary><strong>m_SetHomed <em>(inherited from CM_Encoder_Base)</em></strong> → BOOL</summary>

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
<summary><strong>m_SetPosition <em>(inherited from CM_Encoder_Base)</em></strong> → BOOL</summary>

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
<summary><strong>m_SetServoCommandError <em>(inherited from CM_Encoder_Base)</em></strong> → STRING</summary>

Set Servo Command Error with i_sValue as Error value
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sValue` | `STRING` | INPUT |  |
#### Returns
**STRING**
</details>
<details>
<summary><strong>m_UpdateAxisState <em>(inherited from CM_Encoder_Base)</em></strong></summary>

Update the axis state.
</details>
<details>
<summary><strong>m_WritePositionBias <em>(inherited from CM_Encoder_Base)</em></strong> → BOOL</summary>

Write position bias. 
Uses the Beckhoff library function MC_Home.
Write the bias (&#39;AxisEncoderOffset&#39;) from &#39;i_stConfig.fSetReferencePos)&#39; to the axis.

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
<summary><strong>[m_AddHmi](ITF_Hmi_Base-%28ITF%29-GBL) <em>(inherited from FB_CM_Base)</em></strong> → ITF_Hmi_Base</summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT |  |
#### Returns
**ITF_Hmi_Base**
</details>
