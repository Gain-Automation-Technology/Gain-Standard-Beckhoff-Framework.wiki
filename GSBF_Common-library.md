

<div style="margin-bottom: 12px;">
	<a href="PLC-Library-documentation" style="text-decoration:none;">⬅️ Back to PLC Library documentation</a>
</div>

# GSBF_Common Library

**Version:** 1.0.0.0

Gain Standard Beckhoff Framework or GSBF in shorthand. Contains generic building blocks for implementing control software for machine and process installations.

---

## Dependencies


### Library Dependencies


**External Libraries:**
- **Tc2_EtherCAT** (`Tc2_EtherCAT`)
- **Tc2_IoFunctions** (`Tc2_IoFunctions`)
- **Tc2_Math** (`Tc2_Math`)
- **Tc2_MC2** (`Tc2_MC2`)
- **Tc2_MC2_Drive** (`Tc2_MC2_Drive`)
- **Tc2_Standard** (`Tc2_Standard`)
- **Tc2_System** (`Tc2_System`)
- **Tc2_TcpIp** (`Tc2_TcpIp`)
- **Tc2_Utilities** (`Tc2_Utilities`)
- **Tc2_XmlDataSrv** (`Tc2_XmlDataSrv`)
- **Tc3_EventLogger** (`Tc3_EventLogger`)
- **Tc3_Module** (`Tc3_Module`)


### Used By
The following libraries depend on this library:
- **GSBF_HMI**
- **GSBF_FlyingSaw**
- **GSBF_Camming**


---

## 📁 Major Categories

### Primary Library Sections
- [📁 1. Management Layer](POUs-1_Management_Layer-GSBF_Common)
- [📁 2. Units](POUs-2_Units-GSBF_Common)
- [📁 3. Equipment Modules](POUs-3_Equipment_Modules-GSBF_Common)
- [📁 4. Control Modules](POUs-4_Control_Modules-GSBF_Common)
- [📁 5. Auxiliary](POUs-5_Auxiliary-GSBF_Common)


---

## Structure

<div>
<p><em>Source:</em> <code>D:/a/GSBF_Automation/GSBF_Automation/GSBF_Common/GSBF_Common</code></p>
<ul>
<li><details><summary>GVLs</summary>
<ul>
<li>GVL_GSBF_Common.TcGVL</li>
<li>GVL_Logger.TcGVL</li>
<li>GVL_Network.TcGVL</li>
<li>GVL_TwinCatChecks.TcGVL</li>
</ul>
</details></li>
<li><details><summary>PARAMs</summary>
<ul>
<li>Param_Alarms.TcGVL</li>
<li>Param_Machine.TcGVL</li>
<li>Param_PackML.TcGVL</li>
<li>Param_SequenceControl.TcGVL</li>
<li>Param_System.TcGVL</li>
</ul>
</details></li>
<li><details><summary>POUs</summary>
<ul>
<li>FB_ProgramBase.TcPOU</li>
</ul>
<ul>
<li><details><summary>1_Management_Layer</summary>
<ul>
<li><details><summary>AlarmManagement</summary>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>E_Alarm_Severity.TcDUT</li>
</ul>
</details></li>
<li><details><summary>AlarmCollector</summary>
<ul>
<li>FB_AlarmCollector.TcPOU</li>
</ul>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_AlarmCollector.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>AlarmHandler</summary>
<ul>
<li>FB_AlarmHandler.TcPOU</li>
</ul>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>FB_AlarmHandler_Config.TcPOU</li>
<li>ITF_AlarmHandler.TcIO</li>
<li>ITF_AlarmHandler_Config.TcIO</li>
<li>ITF_AlarmHandlerExtension.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>ProgramError</summary>
<ul>
<li>F_ProgramError_Reset.TcPOU</li>
<li>F_ProgramError_Set.TcPOU</li>
<li>FB_ProgramError.TcPOU</li>
</ul>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_ProgramError.TcIO</li>
<li>ST_ProgramError.TcDUT</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>MachineControlsManagement</summary>
<ul>
<li>FB_MachineControlsManager.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Config</summary>
<ul>
<li>FB_MachineControlsManager_Config.TcPOU</li>
<li>ITF_MachineControlsManager_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>E_MachineControlsManager_Seq_CtrlByStartStop.TcDUT</li>
<li>E_MachineControlsManager_Seq_CtrlByStartStopMode.TcDUT</li>
<li>E_MachineControlsManager_Type.TcDUT</li>
<li>ITF_MachineControlsManager.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>PackMLManagement</summary>
<ul>
<li><details><summary>PackMLStatusManager</summary>
<ul>
<li>FB_PackML_StatusManager.TcPOU</li>
</ul>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_PackML_StatusManager.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>System</summary>
<ul>
<li>FB_System.TcPOU</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>2_Units</summary>
<ul>
<li><details><summary>Base</summary>
<ul>
<li>FB_UN_Base.TcPOU</li>
</ul>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_UN_Base.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>3_Equipment_Modules</summary>
<ul>
<li><details><summary>Base</summary>
<ul>
<li>FB_EM_Base.TcPOU</li>
</ul>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_EM_Base.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>4_Control_Modules</summary>
<ul>
<li><details><summary>Base</summary>
<ul>
<li>FB_CM_Base.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_Base_Config.TcPOU</li>
<li>ITF_CM_Base_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>E_CM_Mode.TcDUT</li>
<li>ITF_CM_Base.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Statistics</summary>
<ul>
<li>FB_CM_Base_Statistics.TcPOU</li>
<li>ITF_CM_Base_Statistics.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>Motion</summary>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>E_CM_Encoder_AxisType.TcDUT</li>
<li>E_CM_Servo_CoupleState.TcDUT</li>
<li>E_CM_Servo_ReferenceSwitchType.TcDUT</li>
<li>E_CM_Servo_Seq_Base.TcDUT</li>
<li>E_CM_Servo_Seq_Home.TcDUT</li>
<li>E_CM_Servo_Seq_Main.TcDUT</li>
<li>E_CM_Servo_Seq_NCWriteBoolParam.TcDUT</li>
<li>E_CM_Servo_Seq_Reset.TcDUT</li>
<li>E_CM_Servo_Seq_WritePositionBias.TcDUT</li>
</ul>
</details></li>
<li><details><summary>CM_Encoder</summary>
<ul>
<li>CM_Encoder.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Alarms</summary>
<ul>
<li>FB_CM_Encoder_Alarms.TcPOU</li>
<li>ITF_CM_Encoder_Alarms.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_Encoder_Config.TcPOU</li>
<li>ITF_CM_Encoder_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>E_CM_Encoder_SeqWriteEncoderSettings.TcDUT</li>
<li>ITF_CM_Encoder.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Hardware</summary>
<ul>
<li>FB_CM_Encoder_Hardware.TcPOU</li>
<li>ITF_CM_Encoder_Hardware.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>CM_Encoder_Base</summary>
<ul>
<li>CM_Encoder_Base.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Alarms</summary>
<ul>
<li>FB_CM_Encoder_Base_Alarms.TcPOU</li>
<li>ITF_CM_Encoder_Base_Alarms.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_Encoder_Base_Config.TcPOU</li>
<li>ITF_CM_Encoder_Base_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>E_CM_Encoder_SeqWriteBias.TcDUT</li>
<li>ITF_CM_Encoder_Base.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>CM_Servo_Base</summary>
<ul>
<li>CM_Servo_Base.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Alarms</summary>
<ul>
<li>FB_CM_Servo_Base_Alarms.TcPOU</li>
<li>ITF_CM_Servo_Base_Alarms.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_Servo_Base_Config.TcPOU</li>
<li>ITF_CM_Servo_Base_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_CM_Servo_Base.TcIO</li>
<li>ITF_CM_ServoAddOn.TcIO</li>
<li>ITF_CM_ServoDrive.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>CM_Servo_Virtual</summary>
<ul>
<li>CM_ServoVirtual.TcPOU</li>
</ul>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_CM_ServoVirtual.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>CM_ServoAX5000</summary>
<ul>
<li>CM_ServoAX5000.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Alarms</summary>
<ul>
<li>FB_CM_ServoAX5000_Alarms.TcPOU</li>
<li>ITF_CM_ServoAX5000_Alarms.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_ServoAX5000_Config.TcPOU</li>
<li>ITF_CM_ServoAX5000_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_CM_ServoAX5000.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Hardware</summary>
<ul>
<li>FB_CM_ServoAX5000_Hardware.TcPOU</li>
<li>ITF_CM_ServoAX5000_Hardware.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>CM_ServoAX8000</summary>
<ul>
<li>CM_ServoAX8000.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Alarms</summary>
<ul>
<li>FB_CM_ServoAX8000_Alarms.TcPOU</li>
<li>ITF_CM_ServoAX8000_Alarms.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_ServoAX8000_Config.TcPOU</li>
<li>ITF_CM_ServoAX8000_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_CM_ServoAX8000.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Hardware</summary>
<ul>
<li>FB_CM_ServoAX8000_Hardware.TcPOU</li>
<li>ITF_CM_ServoAX8000_Hardware.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>CM_ServoEL72xx</summary>
<ul>
<li>CM_ServoEL72XX.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Alarms</summary>
<ul>
<li>FB_CM_ServoEL72xx_Alarms.TcPOU</li>
<li>ITF_CM_ServoEL72xx_Alarms.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_ServoEL72XX_Config.TcPOU</li>
<li>ITF_CM_ServoEL72XX_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_CM_ServoEL72XX.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Hardware</summary>
<ul>
<li>FB_CM_ServoEL72xx_Hardware.TcPOU</li>
<li>ITF_CM_ServoEL72xx_Hardware.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>CM_ServoStepper</summary>
<ul>
<li>CM_ServoStepper.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Alarms</summary>
<ul>
<li>FB_CM_ServoStepper_Alarms.TcPOU</li>
<li>ITF_CM_ServoStepper_Alarms.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_ServoStepper_Config.TcPOU</li>
<li>ITF_CM_ServoStepper_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_CM_ServoStepper.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Hardware</summary>
<ul>
<li>FB_CM_ServoStepper_Hardware.TcPOU</li>
<li>ITF_CM_ServoStepper_Hardware.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>CM_ServoVirtual</summary>
<ul>
<li>CM_ServoVirtual.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Alarms</summary>
<ul>
<li>FB_CM_ServoVirtual_Alarms.TcPOU</li>
<li>ITF_CM_ServoVirtual_Alarms.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_ServoVirtual_Config.TcPOU</li>
<li>ITF_CM_ServoVirtual_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_CM_ServoVirtual.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Hardware</summary>
<ul>
<li>FB_CM_ServoVirtual_Hardware.TcPOU</li>
<li>ITF_CM_ServoVirtual_Hardware.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>Motor</summary>
<ul>
<li><details><summary>CM_Motor_Base</summary>
<ul>
<li>CM_Motor_Base.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_Motor_Base_Config.TcPOU</li>
<li>ITF_CM_Motor_Base_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_CM_Motor_Base.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Statistics</summary>
<ul>
<li>FB_CM_Motor_Base_Statistics.TcPOU</li>
<li>ITF_CM_Motor_Base_Statistics.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>CM_MotorDol</summary>
<ul>
<li><details><summary>CM_MotorDol</summary>
<ul>
<li>CM_MotorDol.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Alarms</summary>
<ul>
<li>FB_CM_MotorDol_Alarms.TcPOU</li>
<li>ITF_CM_MotorDol_Alarms.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_MotorDol_Config.TcPOU</li>
<li>ITF_CM_MotorDol_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_CM_MotorDol.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Hardware</summary>
<ul>
<li>FB_CM_MotorDol_Hardware.TcPOU</li>
<li>ITF_CM_MotorDol_Hardware.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>CM_MotorDol_AnalogPositionFeedback</summary>
<ul>
<li>CM_MotorDol_AF.TcPOU</li>
</ul>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_CM_MotorDol_AF.TcIO</li>
<li>ST_CM_MotorDol_AF_Config.TcDUT</li>
</ul>
<ul>
<li><details><summary>Sequencers</summary>
<ul>
<li>E_CM_MotorDol_AF_Seq_MoveToPos.TcDUT</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>CM_MotorVFD</summary>
<ul>
<li>CM_MotorVFD.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Alarms</summary>
<ul>
<li>FB_CM_MotorVFD_Alarms.TcPOU</li>
<li>ITF_CM_MotorVFD_Alarms.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_MotorVFD_Config.TcPOU</li>
<li>ITF_CM_MotorVFD_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_CM_MotorVFD.TcIO</li>
<li>ITF_CM_MotorVFD_Base.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Hardware</summary>
<ul>
<li>FB_CM_MotorVFD_Hardware.TcPOU</li>
<li>ITF_CM_MotorVFD_Hardware.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>Valve</summary>
<ul>
<li><details><summary>CM_Valve</summary>
<ul>
<li>CM_Valve.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Alarms</summary>
<ul>
<li>FB_CM_Valve_Alarms.TcPOU</li>
<li>ITF_CM_Valve_Alarms.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_Valve_Config.TcPOU</li>
<li>ITF_CM_Valve_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_CM_Valve.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Hardware</summary>
<ul>
<li>FB_CM_Valve_Hardware.TcPOU</li>
<li>ITF_CM_Valve_Hardware.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Statistics</summary>
<ul>
<li>FB_CM_Valve_Statistics.TcPOU</li>
<li>ITF_CM_Valve_Statistics.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>CM_Valve_Base</summary>
<ul>
<li>CM_Valve_Base.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_Valve_Base_Config.TcPOU</li>
<li>ITF_CM_Valve_Base_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>E_CM_Valve_Base_StateOnError_Type.TcDUT</li>
<li>ITF_CM_Valve_Base.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Statistics</summary>
<ul>
<li>FB_CM_Valve_Base_Statistics.TcPOU</li>
<li>ITF_CM_Valve_Base_Statistics.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>CM_ValveAnalog</summary>
<ul>
<li>CM_ValveAnalog.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Alarms</summary>
<ul>
<li>FB_CM_ValveAnalog_Alarms.TcPOU</li>
<li>ITF_CM_ValveAnalog_Alarms.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Config</summary>
<ul>
<li>FB_CM_ValveAnalog_Config.TcPOU</li>
<li>ITF_CM_ValveAnalog_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_CM_ValveAnalog.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Hardware</summary>
<ul>
<li>FB_CM_ValveAnalog_Hardware.TcPOU</li>
<li>ITF_CM_ValveAnalog_Hardware.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Statistics</summary>
<ul>
<li>FB_CM_ValveAnalog_Statistics.TcPOU</li>
<li>ITF_CM_ValveAnalog_Statistics.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>5_Auxiliary</summary>
<ul>
<li>F_bInRange.TcPOU</li>
<li>F_bInWindow.TcPOU</li>
<li>F_sAnyToString.TcPOU</li>
<li>F_tmTaskCycleTime.TcPOU</li>
<li>F_tmTaskCycleTimeLong.TcPOU</li>
</ul>
<ul>
<li><details><summary>Base</summary>
<ul>
<li>FB_Base.TcPOU</li>
<li>FB_BaseExt.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Config</summary>
<ul>
<li>FB_BaseExt_Config.TcPOU</li>
<li>ITF_BaseExt_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_Base.TcIO</li>
<li>ITF_BaseExt.TcIO</li>
</ul>
</details></li>
<li><details><summary>_Statistics</summary>
<ul>
<li>FB_BaseExt_Statistics.TcPOU</li>
<li>ITF_BaseExt_Statistics.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>Calc Math</summary>
<ul>
<li>F_CalcCubicEquation.TcPOU</li>
<li>F_CalcLinearEquation.TcPOU</li>
<li>F_CalcLinearFunctionFrom2Points.TcPOU</li>
<li>F_CalcQuadraticEquation.TcPOU</li>
</ul>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>ST_ComplexValue.TcDUT</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>Calc Math Matrix</summary>
<ul>
<li>F_afMulMatrix33_33.TcPOU</li>
<li>F_stMulMatrix13_33.TcPOU</li>
<li>ST_3DPoint.TcDUT</li>
</ul>
</details></li>
<li><details><summary>Calc Motion Functions</summary>
<ul>
<li>F_bCalcDistanceAndTimeToChangeSpeed.TcPOU</li>
<li>F_fCalcFloorModuloPosition.TcPOU</li>
<li>F_fCalcShortestModuloStopPosition.TcPOU</li>
<li>F_fCalcShortestStopPosition.TcPOU</li>
<li>F_tCalcTravelTime.TcPOU</li>
</ul>
</details></li>
<li><details><summary>Convertors</summary>
<ul>
<li>AMSNETID_TO_T_AmsNetID.TcPOU</li>
</ul>
</details></li>
<li><details><summary>Ethercat</summary>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>ST_ECAT_ExcludeSlaveAlarm.TcDUT</li>
<li>ST_ECAT_PortAddr.TcDUT</li>
</ul>
</details></li>
<li><details><summary>EtherCat_Diagnostics</summary>
<ul>
<li>FB_EtherCat_Diag.TcPOU</li>
</ul>
<ul>
<li><details><summary>DUTs</summary>
<ul>
<li>E_ECAT_CommState.TcDUT</li>
<li>E_ECAT_SeqResetSlaves.TcDUT</li>
<li>ST_ECAT_MasterDevState.TcDUT</li>
<li>ST_ECAT_SlaveState.TcDUT</li>
<li>ST_ECAT_SlaveStateInfo.TcDUT</li>
<li>ST_ECAT_SlaveStateInfoScanned.TcDUT</li>
<li>ST_ECAT_TopologyData.TcDUT</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>EtherCat_DisableSlaveAlarm</summary>
<ul>
<li>FB_EtherCat_DisableSlaveAlarm.TcPOU</li>
</ul>
<ul>
<li><details><summary>DUTs</summary>
<ul>
<li>E_ECAT_StateChange.TcDUT</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>EtherCat_FrameDiag</summary>
<ul>
<li>FB_EtherCat_FrameDiag.TcPOU</li>
</ul>
</details></li>
<li><details><summary>EtherCat_Master</summary>
<ul>
<li>FB_EtherCat_Master.TcPOU</li>
</ul>
</details></li>
<li><details><summary>EtherCat_MasterInfo</summary>
<ul>
<li>FB_EthercatMasterInfo.TcPOU</li>
</ul>
</details></li>
<li><details><summary>EtherCat_NetworkStatus</summary>
<ul>
<li>FB_EtherCat_NetworkStatus.TcPOU</li>
</ul>
<ul>
<li><details><summary>DUTs</summary>
<ul>
<li>FB_EtherCat_NetworkStatus_Config.TcPOU</li>
<li>ITF_EtherCat_NetworkStatus_Config.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>FileHandling</summary>
<ul>
<li><details><summary>FB_CreateDirectory</summary>
<ul>
<li>FB_CreateDirectory.TcPOU</li>
</ul>
<ul>
<li><details><summary>DUTs</summary>
<ul>
<li>E_CreateDirectorySeq.TcDUT</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>Filters</summary>
<ul>
<li>FB_FilterOnOffDelay.TcPOU</li>
<li>FB_FilterRunningAverage.TcPOU</li>
<li>FB_FilterShifting_MultiplePulse.TcPOU</li>
<li>FB_FilterShifting_SinglePulse.TcPOU</li>
<li>FB_Scale.TcPOU</li>
</ul>
</details></li>
<li><details><summary>HMI</summary>
<ul>
<li><details><summary>HMI_Base</summary>
<ul>
<li>FB_HMI_Base.TcPOU</li>
</ul>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_Hmi_Base.TcIO</li>
<li>ITF_Hmi_ModuleBase.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>InstancePath</summary>
<ul>
<li>FB_ReadInstanceName.TcPOU</li>
</ul>
</details></li>
<li><details><summary>IO</summary>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>FB_Analog_Config.TcPOU</li>
<li>ITF_Analog_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>AnalogInput</summary>
<ul>
<li>FB_AnalogInput.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Config</summary>
<ul>
<li>FB_AnalogInput_Config.TcPOU</li>
<li>ITF_AnalogInput_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_AnalogInput.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>AnalogOutput</summary>
<ul>
<li>FB_AnalogOutput.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Config</summary>
<ul>
<li>FB_AnalogOutput_Config.TcPOU</li>
<li>ITF_AnalogOutput_config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_AnalogOutput.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>DigitalInput</summary>
<ul>
<li>FB_DigitalInput.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Config</summary>
<ul>
<li>FB_DigitalInput_Config.TcPOU</li>
<li>ITF_DigitalInput_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_DigitalInput.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>DigitalOutput</summary>
<ul>
<li>FB_DigitalOutput.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Config</summary>
<ul>
<li>FB_DigitalOutput_Config.TcPOU</li>
<li>ITF_DigitalOutput_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_DigitalOutput.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>Light</summary>
<ul>
<li>FB_Light.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Config</summary>
<ul>
<li>FB_Light_Config.TcPOU</li>
<li>ITF_Light_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_Light.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>PushButtonLight</summary>
<ul>
<li>FB_PushButtonLight.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Config</summary>
<ul>
<li>FB_PushButtonLight_Config.TcPOU</li>
<li>ITF_PushButtonLight_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_PushButtonLight.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>Logging</summary>
<ul>
<li>FB_LoggerCore.TcPOU</li>
<li>FB_LoggerToDB.TcPOU</li>
<li>FB_LoggerToFile.TcPOU</li>
<li>FB_LoggerToOutput.TcPOU</li>
<li>FB_LoggerToRemote.TcPOU</li>
<li>FB_LoggerToTcEvent.TcPOU</li>
</ul>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>E_FB_Logger_Seq_Logic.TcDUT</li>
<li>E_LogSeverity.TcDUT</li>
<li>E_LogToFile_FileInterval.TcDUT</li>
<li>E_LogToFile_Seq_DeleteFiles.TcDUT</li>
<li>E_LogType.TcTLEO</li>
<li>ITF_FB_Logger.TcIO</li>
<li>ITF_FB_LoggerToRemote.TcIO</li>
<li>ITF_FB_LogWriter.TcIO</li>
<li>ST_FB_LoggerToRemote.TcDUT</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>PackML</summary>
<ul>
<li>F_PackML_CntrlBitsToCntrlCmd.TcPOU</li>
<li>F_PackML_GetNrOfSubStates.TcPOU</li>
<li>FB_AlarmToPackML.TcPOU</li>
<li>FB_PackML.TcPOU</li>
</ul>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>E_PackML_CntrlCmd.TcDUT</li>
<li>E_PackML_Mode.TcDUT</li>
<li>E_PackML_State.TcDUT</li>
<li>ITF_PackML_Child.TcIO</li>
<li>ITF_PackML_Command.TcIO</li>
<li>ITF_PackML_Data.TcIO</li>
<li>ITF_PackML_Parent.TcIO</li>
<li>ST_PackML_Child.TcDUT</li>
<li>ST_PackML_CntrlCmdBits.TcDUT</li>
<li>ST_PackML_Command.TcDUT</li>
<li>ST_PackML_Config.TcDUT</li>
<li>ST_PackML_Status.TcDUT</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>PID</summary>
<ul>
<li>FB_PidController.TcPOU</li>
</ul>
</details></li>
<li><details><summary>Sequence</summary>
<ul>
<li>FB_SeqControl.TcPOU</li>
<li>FB_SeqLogger.TcPOU</li>
<li>FB_SeqTimer.TcPOU</li>
</ul>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>E_SeqBase.TcDUT</li>
<li>ITF_FB_SeqControl.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>Simulation</summary>
<ul>
<li>FB_Simulation.TcPOU</li>
</ul>
</details></li>
<li><details><summary>StackLight</summary>
<ul>
<li>FB_StackLights.TcPOU</li>
</ul>
<ul>
<li><details><summary>_Config</summary>
<ul>
<li>FB_StackLight_Config.TcPOU</li>
<li>ITF_StackLight_Config.TcIO</li>
</ul>
</details></li>
<li><details><summary>_DUTs</summary>
<ul>
<li>ITF_StackLights.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>Statistics</summary>
<ul>
<li>FB_RunningTime.TcPOU</li>
</ul>
</details></li>
<li><details><summary>TcpIp</summary>
<ul>
<li>FB_TcpIp.TcPOU</li>
<li>FB_TcpIp_UsageExample.TcPOU</li>
</ul>
<ul>
<li><details><summary>_DUTs</summary>
<ul>
<li>E_TCP_SeqSend.TcDUT</li>
<li>ST_TCP_SendVariables.TcDUT</li>
</ul>
</details></li>
<li><details><summary>TcpIpResponder</summary>
<ul>
<li>F_sCreateMessage.TcPOU</li>
<li>F_sParseBuffer.TcPOU</li>
<li>F_sParseMessage.TcPOU</li>
<li>GVL_TcpIpResponder.TcGVL</li>
<li>ITF_TcpIp_Responder.TcIO</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>Timers</summary>
<ul>
<li>FB_FlashPulse.TcPOU</li>
<li>FB_TOF_Retentive.TcPOU</li>
<li>FB_TON_Retentive.TcPOU</li>
</ul>
</details></li>
<li><details><summary>XML</summary>
<ul>
<li>E_XML_Seq.TcDUT</li>
<li>FB_XML.TcPOU</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</div>


---

<details><summary><strong>🔧 POUs</strong> (148)</summary>

### Function Blocks (FB)
- [CM_Encoder](CM_Encoder-(POU)-GSBF_Common)
- [CM_Encoder_Base](CM_Encoder_Base-(POU)-GSBF_Common)
- [CM_Motor_Base](CM_Motor_Base-(POU)-GSBF_Common)
- [CM_MotorDol](CM_MotorDol-(POU)-GSBF_Common)
- [CM_MotorDol_AF](CM_MotorDol_AF-(POU)-GSBF_Common)
- [CM_MotorVFD](CM_MotorVFD-(POU)-GSBF_Common)
- [CM_Servo_Base](CM_Servo_Base-(POU)-GSBF_Common)
- [CM_ServoAX5000](CM_ServoAX5000-(POU)-GSBF_Common)
- [CM_ServoAX8000](CM_ServoAX8000-(POU)-GSBF_Common)
- [CM_ServoEL72XX](CM_ServoEL72XX-(POU)-GSBF_Common)
- [CM_ServoStepper](CM_ServoStepper-(POU)-GSBF_Common)
- [CM_ServoVirtual](CM_ServoVirtual-(POU)-GSBF_Common)
- [CM_ServoVirtual](CM_ServoVirtual-(POU)-GSBF_Common)
- [CM_Valve](CM_Valve-(POU)-GSBF_Common)
- [CM_Valve_Base](CM_Valve_Base-(POU)-GSBF_Common)
- [CM_ValveAnalog](CM_ValveAnalog-(POU)-GSBF_Common)
- [FB_AlarmCollector](FB_AlarmCollector-(POU)-GSBF_Common)
- [FB_AlarmHandler](FB_AlarmHandler-(POU)-GSBF_Common)
- [FB_AlarmHandler_Config](FB_AlarmHandler_Config-(POU)-GSBF_Common)
- [FB_AlarmToPackML](FB_AlarmToPackML-(POU)-GSBF_Common)
- [FB_Analog_Config](FB_Analog_Config-(POU)-GSBF_Common)
- [FB_AnalogInput](FB_AnalogInput-(POU)-GSBF_Common)
- [FB_AnalogInput_Config](FB_AnalogInput_Config-(POU)-GSBF_Common)
- [FB_AnalogOutput](FB_AnalogOutput-(POU)-GSBF_Common)
- [FB_AnalogOutput_Config](FB_AnalogOutput_Config-(POU)-GSBF_Common)
- [FB_Base](FB_Base-(POU)-GSBF_Common)
- [FB_BaseExt](FB_BaseExt-(POU)-GSBF_Common)
- [FB_BaseExt_Config](FB_BaseExt_Config-(POU)-GSBF_Common)
- [FB_BaseExt_Statistics](FB_BaseExt_Statistics-(POU)-GSBF_Common)
- [FB_CM_Base](FB_CM_Base-(POU)-GSBF_Common)
- [FB_CM_Base_Config](FB_CM_Base_Config-(POU)-GSBF_Common)
- [FB_CM_Base_Statistics](FB_CM_Base_Statistics-(POU)-GSBF_Common)
- [FB_CM_Encoder_Alarms](FB_CM_Encoder_Alarms-(POU)-GSBF_Common)
- [FB_CM_Encoder_Base_Alarms](FB_CM_Encoder_Base_Alarms-(POU)-GSBF_Common)
- [FB_CM_Encoder_Base_Config](FB_CM_Encoder_Base_Config-(POU)-GSBF_Common)
- [FB_CM_Encoder_Config](FB_CM_Encoder_Config-(POU)-GSBF_Common)
- [FB_CM_Encoder_Hardware](FB_CM_Encoder_Hardware-(POU)-GSBF_Common)
- [FB_CM_Motor_Base_Config](FB_CM_Motor_Base_Config-(POU)-GSBF_Common)
- [FB_CM_Motor_Base_Statistics](FB_CM_Motor_Base_Statistics-(POU)-GSBF_Common)
- [FB_CM_MotorDol_Alarms](FB_CM_MotorDol_Alarms-(POU)-GSBF_Common)
- [FB_CM_MotorDol_Config](FB_CM_MotorDol_Config-(POU)-GSBF_Common)
- [FB_CM_MotorDol_Hardware](FB_CM_MotorDol_Hardware-(POU)-GSBF_Common)
- [FB_CM_MotorVFD_Alarms](FB_CM_MotorVFD_Alarms-(POU)-GSBF_Common)
- [FB_CM_MotorVFD_Config](FB_CM_MotorVFD_Config-(POU)-GSBF_Common)
- [FB_CM_MotorVFD_Hardware](FB_CM_MotorVFD_Hardware-(POU)-GSBF_Common)
- [FB_CM_Servo_Base_Alarms](FB_CM_Servo_Base_Alarms-(POU)-GSBF_Common)
- [FB_CM_Servo_Base_Config](FB_CM_Servo_Base_Config-(POU)-GSBF_Common)
- [FB_CM_ServoAX5000_Alarms](FB_CM_ServoAX5000_Alarms-(POU)-GSBF_Common)
- [FB_CM_ServoAX5000_Config](FB_CM_ServoAX5000_Config-(POU)-GSBF_Common)
- [FB_CM_ServoAX5000_Hardware](FB_CM_ServoAX5000_Hardware-(POU)-GSBF_Common)
- [FB_CM_ServoAX8000_Alarms](FB_CM_ServoAX8000_Alarms-(POU)-GSBF_Common)
- [FB_CM_ServoAX8000_Config](FB_CM_ServoAX8000_Config-(POU)-GSBF_Common)
- [FB_CM_ServoAX8000_Hardware](FB_CM_ServoAX8000_Hardware-(POU)-GSBF_Common)
- [FB_CM_ServoEL72xx_Alarms](FB_CM_ServoEL72xx_Alarms-(POU)-GSBF_Common)
- [FB_CM_ServoEL72XX_Config](FB_CM_ServoEL72XX_Config-(POU)-GSBF_Common)
- [FB_CM_ServoEL72xx_Hardware](FB_CM_ServoEL72xx_Hardware-(POU)-GSBF_Common)
- [FB_CM_ServoStepper_Alarms](FB_CM_ServoStepper_Alarms-(POU)-GSBF_Common)
- [FB_CM_ServoStepper_Config](FB_CM_ServoStepper_Config-(POU)-GSBF_Common)
- [FB_CM_ServoStepper_Hardware](FB_CM_ServoStepper_Hardware-(POU)-GSBF_Common)
- [FB_CM_ServoVirtual_Alarms](FB_CM_ServoVirtual_Alarms-(POU)-GSBF_Common)
- [FB_CM_ServoVirtual_Config](FB_CM_ServoVirtual_Config-(POU)-GSBF_Common)
- [FB_CM_ServoVirtual_Hardware](FB_CM_ServoVirtual_Hardware-(POU)-GSBF_Common)
- [FB_CM_Valve_Alarms](FB_CM_Valve_Alarms-(POU)-GSBF_Common)
- [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-(POU)-GSBF_Common)
- [FB_CM_Valve_Base_Statistics](FB_CM_Valve_Base_Statistics-(POU)-GSBF_Common)
- [FB_CM_Valve_Config](FB_CM_Valve_Config-(POU)-GSBF_Common)
- [FB_CM_Valve_Hardware](FB_CM_Valve_Hardware-(POU)-GSBF_Common)
- [FB_CM_Valve_Statistics](FB_CM_Valve_Statistics-(POU)-GSBF_Common)
- [FB_CM_ValveAnalog_Alarms](FB_CM_ValveAnalog_Alarms-(POU)-GSBF_Common)
- [FB_CM_ValveAnalog_Config](FB_CM_ValveAnalog_Config-(POU)-GSBF_Common)
- [FB_CM_ValveAnalog_Hardware](FB_CM_ValveAnalog_Hardware-(POU)-GSBF_Common)
- [FB_CM_ValveAnalog_Statistics](FB_CM_ValveAnalog_Statistics-(POU)-GSBF_Common)
- [FB_CreateDirectory](FB_CreateDirectory-(POU)-GSBF_Common)
- [FB_DigitalInput](FB_DigitalInput-(POU)-GSBF_Common)
- [FB_DigitalInput_Config](FB_DigitalInput_Config-(POU)-GSBF_Common)
- [FB_DigitalOutput](FB_DigitalOutput-(POU)-GSBF_Common)
- [FB_DigitalOutput_Config](FB_DigitalOutput_Config-(POU)-GSBF_Common)
- [FB_EM_Base](FB_EM_Base-(POU)-GSBF_Common)
- [FB_EtherCat_Diag](FB_EtherCat_Diag-(POU)-GSBF_Common)
- [FB_EtherCat_DisableSlaveAlarm](FB_EtherCat_DisableSlaveAlarm-(POU)-GSBF_Common)
- [FB_EtherCat_FrameDiag](FB_EtherCat_FrameDiag-(POU)-GSBF_Common)
- [FB_EtherCat_Master](FB_EtherCat_Master-(POU)-GSBF_Common)
- [FB_EtherCat_NetworkStatus](FB_EtherCat_NetworkStatus-(POU)-GSBF_Common)
- [FB_EtherCat_NetworkStatus_Config](FB_EtherCat_NetworkStatus_Config-(POU)-GSBF_Common)
- [FB_EthercatMasterInfo](FB_EthercatMasterInfo-(POU)-GSBF_Common)
- [FB_FilterOnOffDelay](FB_FilterOnOffDelay-(POU)-GSBF_Common)
- [FB_FilterRunningAverage](FB_FilterRunningAverage-(POU)-GSBF_Common)
- [FB_FilterShifting_MultiplePulse](FB_FilterShifting_MultiplePulse-(POU)-GSBF_Common)
- [FB_FilterShifting_SinglePulse](FB_FilterShifting_SinglePulse-(POU)-GSBF_Common)
- [FB_FlashPulse](FB_FlashPulse-(POU)-GSBF_Common)
- [FB_HMI_Base](FB_HMI_Base-(POU)-GSBF_Common)
- [FB_Light](FB_Light-(POU)-GSBF_Common)
- [FB_Light_Config](FB_Light_Config-(POU)-GSBF_Common)
- [FB_LoggerCore](FB_LoggerCore-(POU)-GSBF_Common)
- [FB_LoggerToDB](FB_LoggerToDB-(POU)-GSBF_Common)
- [FB_LoggerToFile](FB_LoggerToFile-(POU)-GSBF_Common)
- [FB_LoggerToOutput](FB_LoggerToOutput-(POU)-GSBF_Common)
- [FB_LoggerToRemote](FB_LoggerToRemote-(POU)-GSBF_Common)
- [FB_LoggerToTcEvent](FB_LoggerToTcEvent-(POU)-GSBF_Common)
- [FB_MachineControlsManager](FB_MachineControlsManager-(POU)-GSBF_Common)
- [FB_MachineControlsManager_Config](FB_MachineControlsManager_Config-(POU)-GSBF_Common)
- [FB_PackML](FB_PackML-(POU)-GSBF_Common)
- [FB_PackML_StatusManager](FB_PackML_StatusManager-(POU)-GSBF_Common)
- [FB_PidController](FB_PidController-(POU)-GSBF_Common)
- [FB_ProgramBase](FB_ProgramBase-(POU)-GSBF_Common)
- [FB_ProgramError](FB_ProgramError-(POU)-GSBF_Common)
- [FB_PushButtonLight](FB_PushButtonLight-(POU)-GSBF_Common)
- [FB_PushButtonLight_Config](FB_PushButtonLight_Config-(POU)-GSBF_Common)
- [FB_ReadInstanceName](FB_ReadInstanceName-(POU)-GSBF_Common)
- [FB_RunningTime](FB_RunningTime-(POU)-GSBF_Common)
- [FB_Scale](FB_Scale-(POU)-GSBF_Common)
- [FB_SeqControl](FB_SeqControl-(POU)-GSBF_Common)
- [FB_SeqLogger](FB_SeqLogger-(POU)-GSBF_Common)
- [FB_SeqTimer](FB_SeqTimer-(POU)-GSBF_Common)
- [FB_Simulation](FB_Simulation-(POU)-GSBF_Common)
- [FB_StackLight_Config](FB_StackLight_Config-(POU)-GSBF_Common)
- [FB_StackLights](FB_StackLights-(POU)-GSBF_Common)
- [FB_System](FB_System-(POU)-GSBF_Common)
- [FB_TcpIp](FB_TcpIp-(POU)-GSBF_Common)
- [FB_TcpIp_UsageExample](FB_TcpIp_UsageExample-(POU)-GSBF_Common)
- [FB_TOF_Retentive](FB_TOF_Retentive-(POU)-GSBF_Common)
- [FB_TON_Retentive](FB_TON_Retentive-(POU)-GSBF_Common)
- [FB_UN_Base](FB_UN_Base-(POU)-GSBF_Common)
- [FB_XML](FB_XML-(POU)-GSBF_Common)

### Functions (FUN)
- [AMSNETID_TO_T_AmsNetID](AMSNETID_TO_T_AmsNetID-(POU)-GSBF_Common)
- [F_afMulMatrix33_33](F_afMulMatrix33_33-(POU)-GSBF_Common)
- [F_bCalcDistanceAndTimeToChangeSpeed](F_bCalcDistanceAndTimeToChangeSpeed-(POU)-GSBF_Common)
- [F_bInRange](F_bInRange-(POU)-GSBF_Common)
- [F_bInWindow](F_bInWindow-(POU)-GSBF_Common)
- [F_CalcCubicEquation](F_CalcCubicEquation-(POU)-GSBF_Common)
- [F_CalcLinearEquation](F_CalcLinearEquation-(POU)-GSBF_Common)
- [F_CalcLinearFunctionFrom2Points](F_CalcLinearFunctionFrom2Points-(POU)-GSBF_Common)
- [F_CalcQuadraticEquation](F_CalcQuadraticEquation-(POU)-GSBF_Common)
- [F_fCalcFloorModuloPosition](F_fCalcFloorModuloPosition-(POU)-GSBF_Common)
- [F_fCalcShortestModuloStopPosition](F_fCalcShortestModuloStopPosition-(POU)-GSBF_Common)
- [F_fCalcShortestStopPosition](F_fCalcShortestStopPosition-(POU)-GSBF_Common)
- [F_PackML_CntrlBitsToCntrlCmd](F_PackML_CntrlBitsToCntrlCmd-(POU)-GSBF_Common)
- [F_PackML_GetNrOfSubStates](F_PackML_GetNrOfSubStates-(POU)-GSBF_Common)
- [F_ProgramError_Reset](F_ProgramError_Reset-(POU)-GSBF_Common)
- [F_ProgramError_Set](F_ProgramError_Set-(POU)-GSBF_Common)
- [F_sAnyToString](F_sAnyToString-(POU)-GSBF_Common)
- [F_sCreateMessage](F_sCreateMessage-(POU)-GSBF_Common)
- [F_sParseBuffer](F_sParseBuffer-(POU)-GSBF_Common)
- [F_sParseMessage](F_sParseMessage-(POU)-GSBF_Common)
- [F_stMulMatrix13_33](F_stMulMatrix13_33-(POU)-GSBF_Common)
- [F_tCalcTravelTime](F_tCalcTravelTime-(POU)-GSBF_Common)
- [F_tmTaskCycleTime](F_tmTaskCycleTime-(POU)-GSBF_Common)
- [F_tmTaskCycleTimeLong](F_tmTaskCycleTimeLong-(POU)-GSBF_Common)

### Programs (PRG)
_No Programs found._

### Other POUs
_No other POUs found._


</details>


---

<details><summary><strong>📊 Data Types (DUTs)</strong> (50)</summary>

### Enumerations (ENUM)
- [E_Alarm_Severity](E_Alarm_Severity-(DUT)-GSBF_Common)
- [E_CM_Encoder_AxisType](E_CM_Encoder_AxisType-(DUT)-GSBF_Common)
- [E_CM_Encoder_SeqWriteBias](E_CM_Encoder_SeqWriteBias-(DUT)-GSBF_Common)
- [E_CM_Encoder_SeqWriteEncoderSettings](E_CM_Encoder_SeqWriteEncoderSettings-(DUT)-GSBF_Common)
- [E_CM_Mode](E_CM_Mode-(DUT)-GSBF_Common)
- [E_CM_MotorDol_AF_Seq_MoveToPos](E_CM_MotorDol_AF_Seq_MoveToPos-(DUT)-GSBF_Common)
- [E_CM_Servo_CoupleState](E_CM_Servo_CoupleState-(DUT)-GSBF_Common)
- [E_CM_Servo_ReferenceSwitchType](E_CM_Servo_ReferenceSwitchType-(DUT)-GSBF_Common)
- [E_CM_Servo_Seq_Base](E_CM_Servo_Seq_Base-(DUT)-GSBF_Common)
- [E_CM_Servo_Seq_Home](E_CM_Servo_Seq_Home-(DUT)-GSBF_Common)
- [E_CM_Servo_Seq_Main](E_CM_Servo_Seq_Main-(DUT)-GSBF_Common)
- [E_CM_Servo_Seq_NCWriteBoolParam](E_CM_Servo_Seq_NCWriteBoolParam-(DUT)-GSBF_Common)
- [E_CM_Servo_Seq_Reset](E_CM_Servo_Seq_Reset-(DUT)-GSBF_Common)
- [E_CM_Servo_Seq_WritePositionBias](E_CM_Servo_Seq_WritePositionBias-(DUT)-GSBF_Common)
- [E_CM_Valve_Base_StateOnError_Type](E_CM_Valve_Base_StateOnError_Type-(DUT)-GSBF_Common)
- [E_CreateDirectorySeq](E_CreateDirectorySeq-(DUT)-GSBF_Common)
- [E_ECAT_CommState](E_ECAT_CommState-(DUT)-GSBF_Common)
- [E_ECAT_SeqResetSlaves](E_ECAT_SeqResetSlaves-(DUT)-GSBF_Common)
- [E_ECAT_StateChange](E_ECAT_StateChange-(DUT)-GSBF_Common)
- [E_FB_Logger_Seq_Logic](E_FB_Logger_Seq_Logic-(DUT)-GSBF_Common)
- [E_LogSeverity](E_LogSeverity-(DUT)-GSBF_Common)
- [E_LogToFile_FileInterval](E_LogToFile_FileInterval-(DUT)-GSBF_Common)
- [E_LogToFile_Seq_DeleteFiles](E_LogToFile_Seq_DeleteFiles-(DUT)-GSBF_Common)
- [E_MachineControlsManager_Seq_CtrlByStartStop](E_MachineControlsManager_Seq_CtrlByStartStop-(DUT)-GSBF_Common)
- [E_MachineControlsManager_Seq_CtrlByStartStopMode](E_MachineControlsManager_Seq_CtrlByStartStopMode-(DUT)-GSBF_Common)
- [E_MachineControlsManager_Type](E_MachineControlsManager_Type-(DUT)-GSBF_Common)
- [E_PackML_CntrlCmd](E_PackML_CntrlCmd-(DUT)-GSBF_Common)
- [E_PackML_Mode](E_PackML_Mode-(DUT)-GSBF_Common)
- [E_PackML_State](E_PackML_State-(DUT)-GSBF_Common)
- [E_SeqBase](E_SeqBase-(DUT)-GSBF_Common)
- [E_TCP_SeqSend](E_TCP_SeqSend-(DUT)-GSBF_Common)
- [E_XML_Seq](E_XML_Seq-(DUT)-GSBF_Common)

### Structures (STRUCT)
- [ST_3DPoint](ST_3DPoint-(DUT)-GSBF_Common)
- [ST_CM_MotorDol_AF_Config](ST_CM_MotorDol_AF_Config-(DUT)-GSBF_Common)
- [ST_ComplexValue](ST_ComplexValue-(DUT)-GSBF_Common)
- [ST_ECAT_ExcludeSlaveAlarm](ST_ECAT_ExcludeSlaveAlarm-(DUT)-GSBF_Common)
- [ST_ECAT_MasterDevState](ST_ECAT_MasterDevState-(DUT)-GSBF_Common)
- [ST_ECAT_PortAddr](ST_ECAT_PortAddr-(DUT)-GSBF_Common)
- [ST_ECAT_SlaveState](ST_ECAT_SlaveState-(DUT)-GSBF_Common)
- [ST_ECAT_SlaveStateInfo](ST_ECAT_SlaveStateInfo-(DUT)-GSBF_Common)
- [ST_ECAT_SlaveStateInfoScanned](ST_ECAT_SlaveStateInfoScanned-(DUT)-GSBF_Common)
- [ST_ECAT_TopologyData](ST_ECAT_TopologyData-(DUT)-GSBF_Common)
- [ST_FB_LoggerToRemote](ST_FB_LoggerToRemote-(DUT)-GSBF_Common)
- [ST_PackML_Child](ST_PackML_Child-(DUT)-GSBF_Common)
- [ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-(DUT)-GSBF_Common)
- [ST_PackML_Command](ST_PackML_Command-(DUT)-GSBF_Common)
- [ST_PackML_Config](ST_PackML_Config-(DUT)-GSBF_Common)
- [ST_PackML_Status](ST_PackML_Status-(DUT)-GSBF_Common)
- [ST_ProgramError](ST_ProgramError-(DUT)-GSBF_Common)
- [ST_TCP_SendVariables](ST_TCP_SendVariables-(DUT)-GSBF_Common)

### Unions (UNION)
_No Unions found._

### Other Data Types
_No other Data Types found._


</details>


</details>


---

<details><summary><strong>🌐 Global Variable Lists (GVLs)</strong> (10)</summary>

- [GVL_GSBF_Common](GVL_GSBF_Common-(GVL)-GSBF_Common)
- [GVL_Logger](GVL_Logger-(GVL)-GSBF_Common)
- [GVL_Network](GVL_Network-(GVL)-GSBF_Common)
- [GVL_TcpIpResponder](GVL_TcpIpResponder-(GVL)-GSBF_Common)
- [GVL_TwinCatChecks](GVL_TwinCatChecks-(GVL)-GSBF_Common)
- [Param_Alarms](Param_Alarms-(GVL)-GSBF_Common)
- [Param_Machine](Param_Machine-(GVL)-GSBF_Common)
- [Param_PackML](Param_PackML-(GVL)-GSBF_Common)
- [Param_SequenceControl](Param_SequenceControl-(GVL)-GSBF_Common)
- [Param_System](Param_System-(GVL)-GSBF_Common)


</details>


---

<details><summary><strong>⚙️ Parameter Lists</strong> (5)</summary>

- [Param_Alarms](Param_Alarms-(GVL)-GSBF_Common)
- [Param_Machine](Param_Machine-(GVL)-GSBF_Common)
- [Param_PackML](Param_PackML-(GVL)-GSBF_Common)
- [Param_SequenceControl](Param_SequenceControl-(GVL)-GSBF_Common)
- [Param_System](Param_System-(GVL)-GSBF_Common)


</details>

---


## 🔗 Quick Links

- [📄 All POUs Overview](All-POUs)
- [📄 All Data Types Overview](All-Data-Types)
- [📄 All GVLs Overview](All-GVLs)
- [📄 All Interfaces Overview](All-Interfaces)
- [🏠 Return to Home](Home)
- [📚 Library Documentation](PLC-Library-documentation)