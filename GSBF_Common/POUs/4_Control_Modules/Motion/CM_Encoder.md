
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder/CM_Encoder.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder/CM_Encoder.TcPOU)


# CM_Encoder (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class CM_Encoder {
        +i_bReqEnable : BOOL [FB_CM_Base]
        +i_bReqReset : BOOL [FB_CM_Base]
        +i_bAlwManualCtrl : BOOL [FB_CM_Base]
        +i_bReqSimulation : BOOL [FB_CM_Base]
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_CM_Base]
        +p_itfAlarms : ITF_CM_Encoder_Alarms
        +p_itfConfig : ITF_CM_Encoder_Config
        +p_itfHardware : ITF_CM_Encoder_Hardware
        +p_itfStatistics : ITF_CM_Base_Statistics
        +p_anActiveCamTables : ARRAY [0..7] OF UINT [CM_Encoder_Base]
        +p_astCamtableState : ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE [CM_Encoder_Base]
        +p_bStaHomed : BOOL [CM_Encoder_Base]
        +p_bStaReady : BOOL [CM_Encoder_Base]
        +p_fStaActAcc : LREAL [CM_Encoder_Base]
        +p_fStaActPos : LREAL [CM_Encoder_Base]
        +p_fStaActSpeed : LREAL [CM_Encoder_Base]
        +p_fStaActTorque : LREAL [CM_Encoder_Base]
        +p_fStaModuloActPos : LREAL [CM_Encoder_Base]
        +p_nStaModuloActTurns : DINT [CM_Encoder_Base]
        +p_nStaNCErrorCode : UDINT [CM_Encoder_Base]
        +p_pIQAxis : POINTER TO AXIS_REF [CM_Encoder_Base]
        +p_rstAxisParameterSet : REFERENCE TO ST_AxisParameterSet [CM_Encoder_Base]
        +p_rstAxisRef : REFERENCE TO AXIS_REF [CM_Encoder_Base]
        +p_rstAxisStatus : REFERENCE TO ST_AxisStatus [CM_Encoder_Base]
        +p_stNcToPlc : NCTOPLC_AXIS_REF [CM_Encoder_Base]
        +p_bAlwManualCtrl : bool [FB_CM_Base]
        +p_bStaEnable : BOOL [FB_CM_Base]
        +p_eAlarmState : E_Alarm_Severity [FB_CM_Base]
        +p_itfAlarmCollector : ITF_AlarmCollector [FB_CM_Base]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddAddOn() : ITF_CM_ServoAddOn [CM_Encoder_Base]
        +m_CalculateBiasOffset() : LREAL [CM_Encoder_Base]
        +m_FastTask() : BOOL [CM_Encoder_Base]
        +m_Main() : INT [CM_Encoder_Base]
        +m_NCReadParam() : BOOL [CM_Encoder_Base]
        +m_NCWriteBoolParam() : BOOL [CM_Encoder_Base]
        +m_NCWriteParam() : BOOL [CM_Encoder_Base]
        +m_ResetCalibration() : BOOL [CM_Encoder_Base]
        +m_SetHomed() : BOOL [CM_Encoder_Base]
        +m_SetPosition() : BOOL [CM_Encoder_Base]
        +m_setServoCommandError() [CM_Encoder_Base]
        +m_UpdateAxisState() [CM_Encoder_Base]
        +m_WritePositionBias() : BOOL [CM_Encoder_Base]
        +m_AddHmi() : ITF_Hmi_Base [FB_CM_Base]
    }

    class CM_Encoder_Base {
    }

    CM_Encoder --|> CM_Encoder_Base : extends

    class ITF_CM_Encoder {
        <<interface>>
    }

    CM_Encoder ..|> ITF_CM_Encoder : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` | FB_CM_Base | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` | `BOOL` | FB_CM_Base | Request reset of all alarms. |
| `i_bAlwManualCtrl` | `BOOL` | FB_CM_Base | Allow manual control from HMI block |
| `i_bReqSimulation` | `BOOL` | FB_CM_Base | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | FB_CM_Base | Interface of the parent alarm collector |









## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAlarms` | `ITF_CM_Encoder_Alarms` |  | Gets the interface to the alarms |
| `p_itfConfig` | `ITF_CM_Encoder_Config` |  | Gets the interface to the configuration |
| `p_itfHardware` | `ITF_CM_Encoder_Hardware` |  | Gets the interface to the hardware |
| `p_itfStatistics` | `ITF_CM_Base_Statistics` |  | Gets the interface to the Statistics |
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
<summary><strong>m_AddAddOn <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_ServoAddOn">ITF_CM_ServoAddOn</a></summary>

Add AddOn (I_CM_ServoAddOn)
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | `ITF_CM_ServoAddOn` | INPUT | Interface I_CM_ServoAddOn |
#### Returns
**ITF_CM_ServoAddOn**
</details>
<details>
<summary><strong>m_CalculateBiasOffset <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → LREAL</summary>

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
<summary><strong>m_FastTask <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Call all the fast task function blocks inside this method. 
Returns TRUE when method is called
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → INT</summary>

Main method of the Control Module
#### Returns
**INT**
</details>
<details>
<summary><strong>m_NCReadParam <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Reads the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_ReadParameter
Returns TRUE when parameter is read.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_nParameterNumber` | `INT` | INPUT | Parameter number to read |
| `q_fValue` | `LREAL` | OUTPUT | Readed parameter value |
| `q_bError` | `BOOL` | OUTPUT | Reading error |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_NCWriteBoolParam <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Writes the value given as input to the BOOL-parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteBoolParameter
Returns TRUE when BOOL parameter is written.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_nParameterNumber` | `INT` | INPUT | Parameter number to write |
| `i_bParaBoolValue` | `BOOL` | INPUT | Value to write |
| `q_bError` | `BOOL` | OUTPUT | Writing error |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_NCWriteParam <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Writes the value given as input to the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteParameter
Returns TRUE when parameter is written.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_nParameterNumber` | `INT` | INPUT | Parameter number to write |
| `i_nParaLRealValue` | `LREAL` | INPUT | Value to write |
| `q_bError` | `BOOL` | OUTPUT | Writing error |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ResetCalibration <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Reset the reference without performing any motion or changing the position.
Uses the Beckhoff library function MC_Home
Returns TRUE when calibration/reference is reset.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_SetHomed <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Set the reference without performing any motion or changing position.
Uses the Beckhoff library function MC_Home
 Returns TRUE if reference is set.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_SetPosition <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Set the actual Position with i_fPosition.
Uses the Beckhoff library function MC_SetPosition
Returns TRUE if actual position is set with i_fPosition
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fPosition` | `LREAL` | INPUT | New actual position |
| `i_bMode` | `BOOL` | INPUT | Relative =True, Absolute = False(Default) |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_setServoCommandError <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong></summary>

Auto-generated description for setServoCommandError.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sMessage` | `STRING` | INPUT | Error Value |
</details>
<details>
<summary><strong>m_UpdateAxisState <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong></summary>

Update the axis state.
</details>
<details>
<summary><strong>m_WritePositionBias <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base">CM_Encoder_Base</a>)</em></strong> → BOOL</summary>

Write position bias. 
Uses the Beckhoff library function MC_Home.
Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.

Returns TRUE if servo is referenced AND ready to move.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_bForceReference` | `BOOL` | INPUT | Do allways a reference also when the axis is already referenced |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_AddHmi <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Base/FB_CM_Base">FB_CM_Base</a>)</em></strong> → <a href="GSBF_Common/POUs/5_Auxiliary/HMI/HMI_Base/_DUTs/ITF_Hmi_Base">ITF_Hmi_Base</a></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT | Hmi interface |
#### Returns
**ITF_Hmi_Base**
</details>
