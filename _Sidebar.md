
# 📁 Home
- [🏠 Home](Home)
- [📋 Gain PLC Standard](Gain-PLC-Standard)
- [📖 PLC Library Documentation](PLC-Library-documentation)
- [🏗️ Library Architecture](Library-Architecture)
- [📚 How to Guides](How-to)
- [📝 Release Notes](ReleaseNotes)
# 📁 Documentation
- [📄 All POUs](All-POUs)
- [📄 All Data Types](All-Data-Types)
- [📄 All GVLs](All-GVLs)
- [📄 All Interfaces](All-Interfaces)

# 📁 Libraries

<details>
<summary>📁 GSBF_Common</summary>

  - [📄 GSBF_Common Overview](GSBF_Common-library)

<details>
<summary>  📁 Code Structure</summary>

<details>
<summary>  📁 <a href="GSBF_Common">GVLs</a></summary>

- [🌐 GVL_GSBF_Common](GVL_GSBF_Common-(GVL)-GSBF_Common)
- [🌐 GVL_Logger](GVL_Logger-(GVL)-GSBF_Common)
- [🌐 GVL_Network](GVL_Network-(GVL)-GSBF_Common)
- [🌐 GVL_TwinCatChecks](GVL_TwinCatChecks-(GVL)-GSBF_Common)


</details>

<details>
<summary>  📁 <a href="PARAMs-GSBF_Common">PARAMs</a></summary>

- [🌐 Param_Alarms](Param_Alarms-(GVL)-GSBF_Common)
- [🌐 Param_Machine](Param_Machine-(GVL)-GSBF_Common)
- [🌐 Param_PackML](Param_PackML-(GVL)-GSBF_Common)
- [🌐 Param_SequenceControl](Param_SequenceControl-(GVL)-GSBF_Common)
- [🌐 Param_System](Param_System-(GVL)-GSBF_Common)


</details>

<details>
<summary>  📁 <a href="GSBF_Common">POUs</a></summary>

- [📄 FB_ProgramBase](FB_ProgramBase-(POU)-GSBF_Common)

<details>
<summary>    📁 <a href="1_Management_Layer-GSBF_Common">1_Management_Layer</a></summary>


<details>
<summary>      📁 <a href="1_Management_Layer-AlarmManagement-GSBF_Common">AlarmManagement</a></summary>


<details>
<summary>        📁 <a href="1_Management_Layer-AlarmManagement-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 E_Alarm_Severity](E_Alarm_Severity-(DUT)-GSBF_Common)


</details>

<details>
<summary>        📁 <a href="1_Management_Layer-AlarmManagement-AlarmCollector-GSBF_Common">AlarmCollector</a></summary>

- [📄 FB_AlarmCollector](FB_AlarmCollector-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="1_Management_Layer-AlarmManagement-AlarmCollector-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_AlarmCollector](ITF_AlarmCollector-(ITF)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="1_Management_Layer-AlarmManagement-AlarmHandler-GSBF_Common">AlarmHandler</a></summary>

- [📄 FB_AlarmHandler](FB_AlarmHandler-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="1_Management_Layer-AlarmManagement-AlarmHandler-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_AlarmHandler](ITF_AlarmHandler-(ITF)-GSBF_Common)
- [🔌 ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-(ITF)-GSBF_Common)
- [🔌 ITF_AlarmHandlerExtension](ITF_AlarmHandlerExtension-(ITF)-GSBF_Common)
- [📄 FB_AlarmHandler_Config](FB_AlarmHandler_Config-(POU)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="1_Management_Layer-AlarmManagement-ProgramError-GSBF_Common">ProgramError</a></summary>

- [📄 F_ProgramError_Reset](F_ProgramError_Reset-(POU)-GSBF_Common)
- [📄 F_ProgramError_Set](F_ProgramError_Set-(POU)-GSBF_Common)
- [📄 FB_ProgramError](FB_ProgramError-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="1_Management_Layer-AlarmManagement-ProgramError-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 ST_ProgramError](ST_ProgramError-(DUT)-GSBF_Common)
- [🔌 ITF_ProgramError](ITF_ProgramError-(ITF)-GSBF_Common)


</details>


</details>


</details>

<details>
<summary>      📁 <a href="1_Management_Layer-MachineControlsManagement-GSBF_Common">MachineControlsManagement</a></summary>

- [📄 FB_MachineControlsManager](FB_MachineControlsManager-(POU)-GSBF_Common)

<details>
<summary>        📁 <a href="1_Management_Layer-MachineControlsManagement-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_MachineControlsManager_Config](ITF_MachineControlsManager_Config-(ITF)-GSBF_Common)
- [📄 FB_MachineControlsManager_Config](FB_MachineControlsManager_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>        📁 <a href="1_Management_Layer-MachineControlsManagement-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 E_MachineControlsManager_Seq_CtrlByStartStop](E_MachineControlsManager_Seq_CtrlByStartStop-(DUT)-GSBF_Common)
- [🔷 E_MachineControlsManager_Seq_CtrlByStartStopMode](E_MachineControlsManager_Seq_CtrlByStartStopMode-(DUT)-GSBF_Common)
- [🔷 E_MachineControlsManager_Type](E_MachineControlsManager_Type-(DUT)-GSBF_Common)
- [🔌 ITF_MachineControlsManager](ITF_MachineControlsManager-(ITF)-GSBF_Common)


</details>


</details>

<details>
<summary>      📁 <a href="1_Management_Layer-PackMLManagement-GSBF_Common">PackMLManagement</a></summary>


<details>
<summary>        📁 <a href="1_Management_Layer-PackMLManagement-PackMLStatusManager-GSBF_Common">PackMLStatusManager</a></summary>

- [📄 FB_PackML_StatusManager](FB_PackML_StatusManager-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="1_Management_Layer-PackMLManagement-PackMLStatusManager-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_PackML_StatusManager](ITF_PackML_StatusManager-(ITF)-GSBF_Common)


</details>


</details>


</details>

<details>
<summary>      📁 <a href="1_Management_Layer-System-GSBF_Common">System</a></summary>

- [📄 FB_System](FB_System-(POU)-GSBF_Common)


</details>


</details>

<details>
<summary>    📁 <a href="2_Units-GSBF_Common">2_Units</a></summary>


<details>
<summary>      📁 <a href="2_Units-Base-GSBF_Common">Base</a></summary>

- [📄 FB_UN_Base](FB_UN_Base-(POU)-GSBF_Common)

<details>
<summary>        📁 <a href="2_Units-Base-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_UN_Base](ITF_UN_Base-(ITF)-GSBF_Common)


</details>


</details>


</details>

<details>
<summary>    📁 <a href="3_Equipment_Modules-GSBF_Common">3_Equipment_Modules</a></summary>


<details>
<summary>      📁 <a href="3_Equipment_Modules-Base-GSBF_Common">Base</a></summary>

- [📄 FB_EM_Base](FB_EM_Base-(POU)-GSBF_Common)

<details>
<summary>        📁 <a href="3_Equipment_Modules-Base-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_EM_Base](ITF_EM_Base-(ITF)-GSBF_Common)


</details>


</details>


</details>

<details>
<summary>    📁 <a href="4_Control_Modules-GSBF_Common">4_Control_Modules</a></summary>


<details>
<summary>      📁 <a href="4_Control_Modules-Base-GSBF_Common">Base</a></summary>

- [📄 FB_CM_Base](FB_CM_Base-(POU)-GSBF_Common)

<details>
<summary>        📁 <a href="4_Control_Modules-Base-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_Base_Config](ITF_CM_Base_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_Base_Config](FB_CM_Base_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Base-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 E_CM_Mode](E_CM_Mode-(DUT)-GSBF_Common)
- [🔌 ITF_CM_Base](ITF_CM_Base-(ITF)-GSBF_Common)


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Base-_Statistics-GSBF_Common">_Statistics</a></summary>

- [🔌 ITF_CM_Base_Statistics](ITF_CM_Base_Statistics-(ITF)-GSBF_Common)
- [📄 FB_CM_Base_Statistics](FB_CM_Base_Statistics-(POU)-GSBF_Common)


</details>


</details>

<details>
<summary>      📁 <a href="4_Control_Modules-Motion-GSBF_Common">Motion</a></summary>


<details>
<summary>        📁 <a href="4_Control_Modules-Motion-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 E_CM_Encoder_AxisType](E_CM_Encoder_AxisType-(DUT)-GSBF_Common)
- [🔷 E_CM_Servo_CoupleState](E_CM_Servo_CoupleState-(DUT)-GSBF_Common)
- [🔷 E_CM_Servo_ReferenceSwitchType](E_CM_Servo_ReferenceSwitchType-(DUT)-GSBF_Common)
- [🔷 E_CM_Servo_Seq_Base](E_CM_Servo_Seq_Base-(DUT)-GSBF_Common)
- [🔷 E_CM_Servo_Seq_Home](E_CM_Servo_Seq_Home-(DUT)-GSBF_Common)
- [🔷 E_CM_Servo_Seq_Main](E_CM_Servo_Seq_Main-(DUT)-GSBF_Common)
- [🔷 E_CM_Servo_Seq_NCWriteBoolParam](E_CM_Servo_Seq_NCWriteBoolParam-(DUT)-GSBF_Common)
- [🔷 E_CM_Servo_Seq_Reset](E_CM_Servo_Seq_Reset-(DUT)-GSBF_Common)
- [🔷 E_CM_Servo_Seq_WritePositionBias](E_CM_Servo_Seq_WritePositionBias-(DUT)-GSBF_Common)


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Motion-CM_Encoder-GSBF_Common">CM_Encoder</a></summary>

- [📄 CM_Encoder](CM_Encoder-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_Encoder-_Alarms-GSBF_Common">_Alarms</a></summary>

- [🔌 ITF_CM_Encoder_Alarms](ITF_CM_Encoder_Alarms-(ITF)-GSBF_Common)
- [📄 FB_CM_Encoder_Alarms](FB_CM_Encoder_Alarms-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_Encoder-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_Encoder_Config](ITF_CM_Encoder_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_Encoder_Config](FB_CM_Encoder_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_Encoder-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 E_CM_Encoder_SeqWriteEncoderSettings](E_CM_Encoder_SeqWriteEncoderSettings-(DUT)-GSBF_Common)
- [🔌 ITF_CM_Encoder](ITF_CM_Encoder-(ITF)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_Encoder-_Hardware-GSBF_Common">_Hardware</a></summary>

- [🔌 ITF_CM_Encoder_Hardware](ITF_CM_Encoder_Hardware-(ITF)-GSBF_Common)
- [📄 FB_CM_Encoder_Hardware](FB_CM_Encoder_Hardware-(POU)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Motion-CM_Encoder_Base-GSBF_Common">CM_Encoder_Base</a></summary>

- [📄 CM_Encoder_Base](CM_Encoder_Base-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_Encoder_Base-_Alarms-GSBF_Common">_Alarms</a></summary>

- [🔌 ITF_CM_Encoder_Base_Alarms](ITF_CM_Encoder_Base_Alarms-(ITF)-GSBF_Common)
- [📄 FB_CM_Encoder_Base_Alarms](FB_CM_Encoder_Base_Alarms-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_Encoder_Base-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_Encoder_Base_Config](ITF_CM_Encoder_Base_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_Encoder_Base_Config](FB_CM_Encoder_Base_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_Encoder_Base-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 E_CM_Encoder_SeqWriteBias](E_CM_Encoder_SeqWriteBias-(DUT)-GSBF_Common)
- [🔌 ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-(ITF)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Motion-CM_Servo_Base-GSBF_Common">CM_Servo_Base</a></summary>

- [📄 CM_Servo_Base](CM_Servo_Base-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_Servo_Base-_Alarms-GSBF_Common">_Alarms</a></summary>

- [🔌 ITF_CM_Servo_Base_Alarms](ITF_CM_Servo_Base_Alarms-(ITF)-GSBF_Common)
- [📄 FB_CM_Servo_Base_Alarms](FB_CM_Servo_Base_Alarms-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_Servo_Base-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_Servo_Base_Config](ITF_CM_Servo_Base_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_Servo_Base_Config](FB_CM_Servo_Base_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_Servo_Base-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_CM_Servo_Base](ITF_CM_Servo_Base-(ITF)-GSBF_Common)
- [🔌 ITF_CM_ServoAddOn](ITF_CM_ServoAddOn-(ITF)-GSBF_Common)
- [🔌 ITF_CM_ServoDrive](ITF_CM_ServoDrive-(ITF)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Motion-CM_Servo_Virtual-GSBF_Common">CM_Servo_Virtual</a></summary>

- [📄 CM_ServoVirtual](CM_ServoVirtual-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_Servo_Virtual-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_CM_ServoVirtual](ITF_CM_ServoVirtual-(ITF)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Motion-CM_ServoAX5000-GSBF_Common">CM_ServoAX5000</a></summary>

- [📄 CM_ServoAX5000](CM_ServoAX5000-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoAX5000-_Alarms-GSBF_Common">_Alarms</a></summary>

- [🔌 ITF_CM_ServoAX5000_Alarms](ITF_CM_ServoAX5000_Alarms-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoAX5000_Alarms](FB_CM_ServoAX5000_Alarms-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoAX5000-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_ServoAX5000_Config](ITF_CM_ServoAX5000_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoAX5000_Config](FB_CM_ServoAX5000_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoAX5000-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_CM_ServoAX5000](ITF_CM_ServoAX5000-(ITF)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoAX5000-_Hardware-GSBF_Common">_Hardware</a></summary>

- [🔌 ITF_CM_ServoAX5000_Hardware](ITF_CM_ServoAX5000_Hardware-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoAX5000_Hardware](FB_CM_ServoAX5000_Hardware-(POU)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Motion-CM_ServoAX8000-GSBF_Common">CM_ServoAX8000</a></summary>

- [📄 CM_ServoAX8000](CM_ServoAX8000-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoAX8000-_Alarms-GSBF_Common">_Alarms</a></summary>

- [🔌 ITF_CM_ServoAX8000_Alarms](ITF_CM_ServoAX8000_Alarms-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoAX8000_Alarms](FB_CM_ServoAX8000_Alarms-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoAX8000-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_ServoAX8000_Config](ITF_CM_ServoAX8000_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoAX8000_Config](FB_CM_ServoAX8000_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoAX8000-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_CM_ServoAX8000](ITF_CM_ServoAX8000-(ITF)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoAX8000-_Hardware-GSBF_Common">_Hardware</a></summary>

- [🔌 ITF_CM_ServoAX8000_Hardware](ITF_CM_ServoAX8000_Hardware-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoAX8000_Hardware](FB_CM_ServoAX8000_Hardware-(POU)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Motion-CM_ServoEL72xx-GSBF_Common">CM_ServoEL72xx</a></summary>

- [📄 CM_ServoEL72XX](CM_ServoEL72XX-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoEL72xx-_Alarms-GSBF_Common">_Alarms</a></summary>

- [🔌 ITF_CM_ServoEL72xx_Alarms](ITF_CM_ServoEL72xx_Alarms-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoEL72xx_Alarms](FB_CM_ServoEL72xx_Alarms-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoEL72xx-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_ServoEL72XX_Config](ITF_CM_ServoEL72XX_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoEL72XX_Config](FB_CM_ServoEL72XX_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoEL72xx-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_CM_ServoEL72XX](ITF_CM_ServoEL72XX-(ITF)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoEL72xx-_Hardware-GSBF_Common">_Hardware</a></summary>

- [🔌 ITF_CM_ServoEL72xx_Hardware](ITF_CM_ServoEL72xx_Hardware-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoEL72xx_Hardware](FB_CM_ServoEL72xx_Hardware-(POU)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Motion-CM_ServoStepper-GSBF_Common">CM_ServoStepper</a></summary>

- [📄 CM_ServoStepper](CM_ServoStepper-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoStepper-_Alarms-GSBF_Common">_Alarms</a></summary>

- [🔌 ITF_CM_ServoStepper_Alarms](ITF_CM_ServoStepper_Alarms-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoStepper_Alarms](FB_CM_ServoStepper_Alarms-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoStepper-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_ServoStepper_Config](ITF_CM_ServoStepper_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoStepper_Config](FB_CM_ServoStepper_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoStepper-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_CM_ServoStepper](ITF_CM_ServoStepper-(ITF)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoStepper-_Hardware-GSBF_Common">_Hardware</a></summary>

- [🔌 ITF_CM_ServoStepper_Hardware](ITF_CM_ServoStepper_Hardware-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoStepper_Hardware](FB_CM_ServoStepper_Hardware-(POU)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Motion-CM_ServoVirtual-GSBF_Common">CM_ServoVirtual</a></summary>

- [📄 CM_ServoVirtual](CM_ServoVirtual-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoVirtual-_Alarms-GSBF_Common">_Alarms</a></summary>

- [🔌 ITF_CM_ServoVirtual_Alarms](ITF_CM_ServoVirtual_Alarms-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoVirtual_Alarms](FB_CM_ServoVirtual_Alarms-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoVirtual-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_ServoVirtual_Config](ITF_CM_ServoVirtual_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoVirtual_Config](FB_CM_ServoVirtual_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoVirtual-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_CM_ServoVirtual](ITF_CM_ServoVirtual-(ITF)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motion-CM_ServoVirtual-_Hardware-GSBF_Common">_Hardware</a></summary>

- [🔌 ITF_CM_ServoVirtual_Hardware](ITF_CM_ServoVirtual_Hardware-(ITF)-GSBF_Common)
- [📄 FB_CM_ServoVirtual_Hardware](FB_CM_ServoVirtual_Hardware-(POU)-GSBF_Common)


</details>


</details>


</details>

<details>
<summary>      📁 <a href="4_Control_Modules-Motor-GSBF_Common">Motor</a></summary>


<details>
<summary>        📁 <a href="4_Control_Modules-Motor-CM_Motor_Base-GSBF_Common">CM_Motor_Base</a></summary>

- [📄 CM_Motor_Base](CM_Motor_Base-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="4_Control_Modules-Motor-CM_Motor_Base-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_Motor_Base_Config](ITF_CM_Motor_Base_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_Motor_Base_Config](FB_CM_Motor_Base_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motor-CM_Motor_Base-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_CM_Motor_Base](ITF_CM_Motor_Base-(ITF)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motor-CM_Motor_Base-_Statistics-GSBF_Common">_Statistics</a></summary>

- [🔌 ITF_CM_Motor_Base_Statistics](ITF_CM_Motor_Base_Statistics-(ITF)-GSBF_Common)
- [📄 FB_CM_Motor_Base_Statistics](FB_CM_Motor_Base_Statistics-(POU)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Motor-CM_MotorDol-GSBF_Common">CM_MotorDol</a></summary>


<details>
<summary>          📁 <a href="4_Control_Modules-Motor-CM_MotorDol-CM_MotorDol-GSBF_Common">CM_MotorDol</a></summary>

- [📄 CM_MotorDol](CM_MotorDol-(POU)-GSBF_Common)

<details>
<summary>            📁 <a href="4_Control_Modules-Motor-CM_MotorDol-CM_MotorDol-_Alarms-GSBF_Common">_Alarms</a></summary>

- [🔌 ITF_CM_MotorDol_Alarms](ITF_CM_MotorDol_Alarms-(ITF)-GSBF_Common)
- [📄 FB_CM_MotorDol_Alarms](FB_CM_MotorDol_Alarms-(POU)-GSBF_Common)


</details>

<details>
<summary>            📁 <a href="4_Control_Modules-Motor-CM_MotorDol-CM_MotorDol-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_MotorDol_Config](ITF_CM_MotorDol_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_MotorDol_Config](FB_CM_MotorDol_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>            📁 <a href="4_Control_Modules-Motor-CM_MotorDol-CM_MotorDol-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_CM_MotorDol](ITF_CM_MotorDol-(ITF)-GSBF_Common)


</details>

<details>
<summary>            📁 <a href="4_Control_Modules-Motor-CM_MotorDol-CM_MotorDol-_Hardware-GSBF_Common">_Hardware</a></summary>

- [🔌 ITF_CM_MotorDol_Hardware](ITF_CM_MotorDol_Hardware-(ITF)-GSBF_Common)
- [📄 FB_CM_MotorDol_Hardware](FB_CM_MotorDol_Hardware-(POU)-GSBF_Common)


</details>


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motor-CM_MotorDol-CM_MotorDol_AnalogPositionFeedback-GSBF_Common">CM_MotorDol_AnalogPositionFeedback</a></summary>

- [📄 CM_MotorDol_AF](CM_MotorDol_AF-(POU)-GSBF_Common)

<details>
<summary>            📁 <a href="4_Control_Modules-Motor-CM_MotorDol-CM_MotorDol_AnalogPositionFeedback-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 ST_CM_MotorDol_AF_Config](ST_CM_MotorDol_AF_Config-(DUT)-GSBF_Common)
- [🔌 ITF_CM_MotorDol_AF](ITF_CM_MotorDol_AF-(ITF)-GSBF_Common)

<details>
<summary>              📁 <a href="4_Control_Modules-Motor-CM_MotorDol-CM_MotorDol_AnalogPositionFeedback-_DUTs-Sequencers-GSBF_Common">Sequencers</a></summary>

- [🔷 E_CM_MotorDol_AF_Seq_MoveToPos](E_CM_MotorDol_AF_Seq_MoveToPos-(DUT)-GSBF_Common)


</details>


</details>


</details>


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Motor-CM_MotorVFD-GSBF_Common">CM_MotorVFD</a></summary>

- [📄 CM_MotorVFD](CM_MotorVFD-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="4_Control_Modules-Motor-CM_MotorVFD-_Alarms-GSBF_Common">_Alarms</a></summary>

- [🔌 ITF_CM_MotorVFD_Alarms](ITF_CM_MotorVFD_Alarms-(ITF)-GSBF_Common)
- [📄 FB_CM_MotorVFD_Alarms](FB_CM_MotorVFD_Alarms-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motor-CM_MotorVFD-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_MotorVFD_Config](ITF_CM_MotorVFD_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_MotorVFD_Config](FB_CM_MotorVFD_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motor-CM_MotorVFD-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_CM_MotorVFD](ITF_CM_MotorVFD-(ITF)-GSBF_Common)
- [🔌 ITF_CM_MotorVFD_Base](ITF_CM_MotorVFD_Base-(ITF)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Motor-CM_MotorVFD-_Hardware-GSBF_Common">_Hardware</a></summary>

- [🔌 ITF_CM_MotorVFD_Hardware](ITF_CM_MotorVFD_Hardware-(ITF)-GSBF_Common)
- [📄 FB_CM_MotorVFD_Hardware](FB_CM_MotorVFD_Hardware-(POU)-GSBF_Common)


</details>


</details>


</details>

<details>
<summary>      📁 <a href="4_Control_Modules-Valve-GSBF_Common">Valve</a></summary>


<details>
<summary>        📁 <a href="4_Control_Modules-Valve-CM_Valve-GSBF_Common">CM_Valve</a></summary>

- [📄 CM_Valve](CM_Valve-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="4_Control_Modules-Valve-CM_Valve-_Alarms-GSBF_Common">_Alarms</a></summary>

- [🔌 ITF_CM_Valve_Alarms](ITF_CM_Valve_Alarms-(ITF)-GSBF_Common)
- [📄 FB_CM_Valve_Alarms](FB_CM_Valve_Alarms-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Valve-CM_Valve-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_Valve_Config](ITF_CM_Valve_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_Valve_Config](FB_CM_Valve_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Valve-CM_Valve-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_CM_Valve](ITF_CM_Valve-(ITF)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Valve-CM_Valve-_Hardware-GSBF_Common">_Hardware</a></summary>

- [🔌 ITF_CM_Valve_Hardware](ITF_CM_Valve_Hardware-(ITF)-GSBF_Common)
- [📄 FB_CM_Valve_Hardware](FB_CM_Valve_Hardware-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Valve-CM_Valve-_Statistics-GSBF_Common">_Statistics</a></summary>

- [🔌 ITF_CM_Valve_Statistics](ITF_CM_Valve_Statistics-(ITF)-GSBF_Common)
- [📄 FB_CM_Valve_Statistics](FB_CM_Valve_Statistics-(POU)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Valve-CM_Valve_Base-GSBF_Common">CM_Valve_Base</a></summary>

- [📄 CM_Valve_Base](CM_Valve_Base-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="4_Control_Modules-Valve-CM_Valve_Base-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_Valve_Base_Config](ITF_CM_Valve_Base_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Valve-CM_Valve_Base-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 E_CM_Valve_Base_StateOnError_Type](E_CM_Valve_Base_StateOnError_Type-(DUT)-GSBF_Common)
- [🔌 ITF_CM_Valve_Base](ITF_CM_Valve_Base-(ITF)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Valve-CM_Valve_Base-_Statistics-GSBF_Common">_Statistics</a></summary>

- [🔌 ITF_CM_Valve_Base_Statistics](ITF_CM_Valve_Base_Statistics-(ITF)-GSBF_Common)
- [📄 FB_CM_Valve_Base_Statistics](FB_CM_Valve_Base_Statistics-(POU)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="4_Control_Modules-Valve-CM_ValveAnalog-GSBF_Common">CM_ValveAnalog</a></summary>

- [📄 CM_ValveAnalog](CM_ValveAnalog-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="4_Control_Modules-Valve-CM_ValveAnalog-_Alarms-GSBF_Common">_Alarms</a></summary>

- [🔌 ITF_CM_ValveAnalog_Alarms](ITF_CM_ValveAnalog_Alarms-(ITF)-GSBF_Common)
- [📄 FB_CM_ValveAnalog_Alarms](FB_CM_ValveAnalog_Alarms-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Valve-CM_ValveAnalog-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_CM_ValveAnalog_Config](ITF_CM_ValveAnalog_Config-(ITF)-GSBF_Common)
- [📄 FB_CM_ValveAnalog_Config](FB_CM_ValveAnalog_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Valve-CM_ValveAnalog-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_CM_ValveAnalog](ITF_CM_ValveAnalog-(ITF)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Valve-CM_ValveAnalog-_Hardware-GSBF_Common">_Hardware</a></summary>

- [🔌 ITF_CM_ValveAnalog_Hardware](ITF_CM_ValveAnalog_Hardware-(ITF)-GSBF_Common)
- [📄 FB_CM_ValveAnalog_Hardware](FB_CM_ValveAnalog_Hardware-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="4_Control_Modules-Valve-CM_ValveAnalog-_Statistics-GSBF_Common">_Statistics</a></summary>

- [🔌 ITF_CM_ValveAnalog_Statistics](ITF_CM_ValveAnalog_Statistics-(ITF)-GSBF_Common)
- [📄 FB_CM_ValveAnalog_Statistics](FB_CM_ValveAnalog_Statistics-(POU)-GSBF_Common)


</details>


</details>


</details>


</details>

<details>
<summary>    📁 <a href="5_Auxiliary-GSBF_Common">5_Auxiliary</a></summary>

- [📄 F_bInRange](F_bInRange-(POU)-GSBF_Common)
- [📄 F_bInWindow](F_bInWindow-(POU)-GSBF_Common)
- [📄 F_sAnyToString](F_sAnyToString-(POU)-GSBF_Common)
- [📄 F_tmTaskCycleTime](F_tmTaskCycleTime-(POU)-GSBF_Common)
- [📄 F_tmTaskCycleTimeLong](F_tmTaskCycleTimeLong-(POU)-GSBF_Common)

<details>
<summary>      📁 <a href="5_Auxiliary-Base-GSBF_Common">Base</a></summary>

- [📄 FB_Base](FB_Base-(POU)-GSBF_Common)
- [📄 FB_BaseExt](FB_BaseExt-(POU)-GSBF_Common)

<details>
<summary>        📁 <a href="5_Auxiliary-Base-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_BaseExt_Config](ITF_BaseExt_Config-(ITF)-GSBF_Common)
- [📄 FB_BaseExt_Config](FB_BaseExt_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-Base-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_Base](ITF_Base-(ITF)-GSBF_Common)
- [🔌 ITF_BaseExt](ITF_BaseExt-(ITF)-GSBF_Common)


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-Base-_Statistics-GSBF_Common">_Statistics</a></summary>

- [🔌 ITF_BaseExt_Statistics](ITF_BaseExt_Statistics-(ITF)-GSBF_Common)
- [📄 FB_BaseExt_Statistics](FB_BaseExt_Statistics-(POU)-GSBF_Common)


</details>


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-Calc-Math-GSBF_Common">Calc Math</a></summary>

- [📄 F_CalcCubicEquation](F_CalcCubicEquation-(POU)-GSBF_Common)
- [📄 F_CalcLinearEquation](F_CalcLinearEquation-(POU)-GSBF_Common)
- [📄 F_CalcLinearFunctionFrom2Points](F_CalcLinearFunctionFrom2Points-(POU)-GSBF_Common)
- [📄 F_CalcQuadraticEquation](F_CalcQuadraticEquation-(POU)-GSBF_Common)

<details>
<summary>        📁 <a href="5_Auxiliary-Calc-Math-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 ST_ComplexValue](ST_ComplexValue-(DUT)-GSBF_Common)


</details>


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-Calc-Math-Matrix-GSBF_Common">Calc Math Matrix</a></summary>

- [🔷 ST_3DPoint](ST_3DPoint-(DUT)-GSBF_Common)
- [📄 F_afMulMatrix33_33](F_afMulMatrix33_33-(POU)-GSBF_Common)
- [📄 F_stMulMatrix13_33](F_stMulMatrix13_33-(POU)-GSBF_Common)


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-Calc-Motion-Functions-GSBF_Common">Calc Motion Functions</a></summary>

- [📄 F_bCalcDistanceAndTimeToChangeSpeed](F_bCalcDistanceAndTimeToChangeSpeed-(POU)-GSBF_Common)
- [📄 F_fCalcFloorModuloPosition](F_fCalcFloorModuloPosition-(POU)-GSBF_Common)
- [📄 F_fCalcShortestModuloStopPosition](F_fCalcShortestModuloStopPosition-(POU)-GSBF_Common)
- [📄 F_fCalcShortestStopPosition](F_fCalcShortestStopPosition-(POU)-GSBF_Common)
- [📄 F_tCalcTravelTime](F_tCalcTravelTime-(POU)-GSBF_Common)


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-Convertors-GSBF_Common">Convertors</a></summary>

- [📄 AMSNETID_TO_T_AmsNetID](AMSNETID_TO_T_AmsNetID-(POU)-GSBF_Common)


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-Ethercat-GSBF_Common">Ethercat</a></summary>


<details>
<summary>        📁 <a href="5_Auxiliary-Ethercat-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 ST_ECAT_ExcludeSlaveAlarm](ST_ECAT_ExcludeSlaveAlarm-(DUT)-GSBF_Common)
- [🔷 ST_ECAT_PortAddr](ST_ECAT_PortAddr-(DUT)-GSBF_Common)


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-Ethercat-EtherCat_Diagnostics-GSBF_Common">EtherCat_Diagnostics</a></summary>

- [📄 FB_EtherCat_Diag](FB_EtherCat_Diag-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="5_Auxiliary-Ethercat-EtherCat_Diagnostics-GSBF_Common">DUTs</a></summary>

- [🔷 E_ECAT_CommState](E_ECAT_CommState-(DUT)-GSBF_Common)
- [🔷 E_ECAT_SeqResetSlaves](E_ECAT_SeqResetSlaves-(DUT)-GSBF_Common)
- [🔷 ST_ECAT_MasterDevState](ST_ECAT_MasterDevState-(DUT)-GSBF_Common)
- [🔷 ST_ECAT_SlaveState](ST_ECAT_SlaveState-(DUT)-GSBF_Common)
- [🔷 ST_ECAT_SlaveStateInfo](ST_ECAT_SlaveStateInfo-(DUT)-GSBF_Common)
- [🔷 ST_ECAT_SlaveStateInfoScanned](ST_ECAT_SlaveStateInfoScanned-(DUT)-GSBF_Common)
- [🔷 ST_ECAT_TopologyData](ST_ECAT_TopologyData-(DUT)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-Ethercat-EtherCat_DisableSlaveAlarm-GSBF_Common">EtherCat_DisableSlaveAlarm</a></summary>

- [📄 FB_EtherCat_DisableSlaveAlarm](FB_EtherCat_DisableSlaveAlarm-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="5_Auxiliary-Ethercat-EtherCat_DisableSlaveAlarm-GSBF_Common">DUTs</a></summary>

- [🔷 E_ECAT_StateChange](E_ECAT_StateChange-(DUT)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-Ethercat-EtherCat_FrameDiag-GSBF_Common">EtherCat_FrameDiag</a></summary>

- [📄 FB_EtherCat_FrameDiag](FB_EtherCat_FrameDiag-(POU)-GSBF_Common)


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-Ethercat-EtherCat_Master-GSBF_Common">EtherCat_Master</a></summary>

- [📄 FB_EtherCat_Master](FB_EtherCat_Master-(POU)-GSBF_Common)


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-Ethercat-EtherCat_MasterInfo-GSBF_Common">EtherCat_MasterInfo</a></summary>

- [📄 FB_EthercatMasterInfo](FB_EthercatMasterInfo-(POU)-GSBF_Common)


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-Ethercat-EtherCat_NetworkStatus-GSBF_Common">EtherCat_NetworkStatus</a></summary>

- [📄 FB_EtherCat_NetworkStatus](FB_EtherCat_NetworkStatus-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="5_Auxiliary-Ethercat-EtherCat_NetworkStatus-GSBF_Common">DUTs</a></summary>

- [🔌 ITF_EtherCat_NetworkStatus_Config](ITF_EtherCat_NetworkStatus_Config-(ITF)-GSBF_Common)
- [📄 FB_EtherCat_NetworkStatus_Config](FB_EtherCat_NetworkStatus_Config-(POU)-GSBF_Common)


</details>


</details>


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-FileHandling-GSBF_Common">FileHandling</a></summary>


<details>
<summary>        📁 <a href="5_Auxiliary-FileHandling-FB_CreateDirectory-GSBF_Common">FB_CreateDirectory</a></summary>

- [📄 FB_CreateDirectory](FB_CreateDirectory-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="5_Auxiliary-FileHandling-FB_CreateDirectory-GSBF_Common">DUTs</a></summary>

- [🔷 E_CreateDirectorySeq](E_CreateDirectorySeq-(DUT)-GSBF_Common)


</details>


</details>


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-Filters-GSBF_Common">Filters</a></summary>

- [📄 FB_FilterOnOffDelay](FB_FilterOnOffDelay-(POU)-GSBF_Common)
- [📄 FB_FilterRunningAverage](FB_FilterRunningAverage-(POU)-GSBF_Common)
- [📄 FB_FilterShifting_MultiplePulse](FB_FilterShifting_MultiplePulse-(POU)-GSBF_Common)
- [📄 FB_FilterShifting_SinglePulse](FB_FilterShifting_SinglePulse-(POU)-GSBF_Common)
- [📄 FB_Scale](FB_Scale-(POU)-GSBF_Common)


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-HMI-GSBF_Common">HMI</a></summary>


<details>
<summary>        📁 <a href="5_Auxiliary-HMI-HMI_Base-GSBF_Common">HMI_Base</a></summary>

- [📄 FB_HMI_Base](FB_HMI_Base-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="5_Auxiliary-HMI-HMI_Base-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_Hmi_Base](ITF_Hmi_Base-(ITF)-GSBF_Common)
- [🔌 ITF_Hmi_ModuleBase](ITF_Hmi_ModuleBase-(ITF)-GSBF_Common)


</details>


</details>


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-InstancePath-GSBF_Common">InstancePath</a></summary>

- [📄 FB_ReadInstanceName](FB_ReadInstanceName-(POU)-GSBF_Common)


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-IO-GSBF_Common">IO</a></summary>


<details>
<summary>        📁 <a href="5_Auxiliary-IO-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_Analog_Config](ITF_Analog_Config-(ITF)-GSBF_Common)
- [📄 FB_Analog_Config](FB_Analog_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-IO-AnalogInput-GSBF_Common">AnalogInput</a></summary>

- [📄 FB_AnalogInput](FB_AnalogInput-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="5_Auxiliary-IO-AnalogInput-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_AnalogInput_Config](ITF_AnalogInput_Config-(ITF)-GSBF_Common)
- [📄 FB_AnalogInput_Config](FB_AnalogInput_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="5_Auxiliary-IO-AnalogInput-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_AnalogInput](ITF_AnalogInput-(ITF)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-IO-AnalogOutput-GSBF_Common">AnalogOutput</a></summary>

- [📄 FB_AnalogOutput](FB_AnalogOutput-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="5_Auxiliary-IO-AnalogOutput-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_AnalogOutput_config](ITF_AnalogOutput_config-(ITF)-GSBF_Common)
- [📄 FB_AnalogOutput_Config](FB_AnalogOutput_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="5_Auxiliary-IO-AnalogOutput-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_AnalogOutput](ITF_AnalogOutput-(ITF)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-IO-DigitalInput-GSBF_Common">DigitalInput</a></summary>

- [📄 FB_DigitalInput](FB_DigitalInput-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="5_Auxiliary-IO-DigitalInput-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_DigitalInput_Config](ITF_DigitalInput_Config-(ITF)-GSBF_Common)
- [📄 FB_DigitalInput_Config](FB_DigitalInput_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="5_Auxiliary-IO-DigitalInput-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_DigitalInput](ITF_DigitalInput-(ITF)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-IO-DigitalOutput-GSBF_Common">DigitalOutput</a></summary>

- [📄 FB_DigitalOutput](FB_DigitalOutput-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="5_Auxiliary-IO-DigitalOutput-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-(ITF)-GSBF_Common)
- [📄 FB_DigitalOutput_Config](FB_DigitalOutput_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="5_Auxiliary-IO-DigitalOutput-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_DigitalOutput](ITF_DigitalOutput-(ITF)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-IO-Light-GSBF_Common">Light</a></summary>

- [📄 FB_Light](FB_Light-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="5_Auxiliary-IO-Light-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_Light_Config](ITF_Light_Config-(ITF)-GSBF_Common)
- [📄 FB_Light_Config](FB_Light_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="5_Auxiliary-IO-Light-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_Light](ITF_Light-(ITF)-GSBF_Common)


</details>


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-IO-PushButtonLight-GSBF_Common">PushButtonLight</a></summary>

- [📄 FB_PushButtonLight](FB_PushButtonLight-(POU)-GSBF_Common)

<details>
<summary>          📁 <a href="5_Auxiliary-IO-PushButtonLight-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_PushButtonLight_Config](ITF_PushButtonLight_Config-(ITF)-GSBF_Common)
- [📄 FB_PushButtonLight_Config](FB_PushButtonLight_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>          📁 <a href="5_Auxiliary-IO-PushButtonLight-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_PushButtonLight](ITF_PushButtonLight-(ITF)-GSBF_Common)


</details>


</details>


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-Logging-GSBF_Common">Logging</a></summary>

- [📄 FB_LoggerCore](FB_LoggerCore-(POU)-GSBF_Common)
- [📄 FB_LoggerToDB](FB_LoggerToDB-(POU)-GSBF_Common)
- [📄 FB_LoggerToFile](FB_LoggerToFile-(POU)-GSBF_Common)
- [📄 FB_LoggerToOutput](FB_LoggerToOutput-(POU)-GSBF_Common)
- [📄 FB_LoggerToRemote](FB_LoggerToRemote-(POU)-GSBF_Common)
- [📄 FB_LoggerToTcEvent](FB_LoggerToTcEvent-(POU)-GSBF_Common)

<details>
<summary>        📁 <a href="5_Auxiliary-Logging-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 E_FB_Logger_Seq_Logic](E_FB_Logger_Seq_Logic-(DUT)-GSBF_Common)
- [🔷 E_LogSeverity](E_LogSeverity-(DUT)-GSBF_Common)
- [🔷 E_LogToFile_FileInterval](E_LogToFile_FileInterval-(DUT)-GSBF_Common)
- [🔷 E_LogToFile_Seq_DeleteFiles](E_LogToFile_Seq_DeleteFiles-(DUT)-GSBF_Common)
- [🔷 ST_FB_LoggerToRemote](ST_FB_LoggerToRemote-(DUT)-GSBF_Common)
- [🔌 ITF_FB_Logger](ITF_FB_Logger-(ITF)-GSBF_Common)
- [🔌 ITF_FB_LoggerToRemote](ITF_FB_LoggerToRemote-(ITF)-GSBF_Common)
- [🔌 ITF_FB_LogWriter](ITF_FB_LogWriter-(ITF)-GSBF_Common)


</details>


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-PackML-GSBF_Common">PackML</a></summary>

- [📄 F_PackML_CntrlBitsToCntrlCmd](F_PackML_CntrlBitsToCntrlCmd-(POU)-GSBF_Common)
- [📄 F_PackML_GetNrOfSubStates](F_PackML_GetNrOfSubStates-(POU)-GSBF_Common)
- [📄 FB_AlarmToPackML](FB_AlarmToPackML-(POU)-GSBF_Common)
- [📄 FB_PackML](FB_PackML-(POU)-GSBF_Common)

<details>
<summary>        📁 <a href="5_Auxiliary-PackML-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 E_PackML_CntrlCmd](E_PackML_CntrlCmd-(DUT)-GSBF_Common)
- [🔷 E_PackML_Mode](E_PackML_Mode-(DUT)-GSBF_Common)
- [🔷 E_PackML_State](E_PackML_State-(DUT)-GSBF_Common)
- [🔷 ST_PackML_Child](ST_PackML_Child-(DUT)-GSBF_Common)
- [🔷 ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-(DUT)-GSBF_Common)
- [🔷 ST_PackML_Command](ST_PackML_Command-(DUT)-GSBF_Common)
- [🔷 ST_PackML_Config](ST_PackML_Config-(DUT)-GSBF_Common)
- [🔷 ST_PackML_Status](ST_PackML_Status-(DUT)-GSBF_Common)
- [🔌 ITF_PackML_Child](ITF_PackML_Child-(ITF)-GSBF_Common)
- [🔌 ITF_PackML_Command](ITF_PackML_Command-(ITF)-GSBF_Common)
- [🔌 ITF_PackML_Data](ITF_PackML_Data-(ITF)-GSBF_Common)
- [🔌 ITF_PackML_Parent](ITF_PackML_Parent-(ITF)-GSBF_Common)


</details>


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-PID-GSBF_Common">PID</a></summary>

- [📄 FB_PidController](FB_PidController-(POU)-GSBF_Common)


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-Sequence-GSBF_Common">Sequence</a></summary>

- [📄 FB_SeqControl](FB_SeqControl-(POU)-GSBF_Common)
- [📄 FB_SeqLogger](FB_SeqLogger-(POU)-GSBF_Common)
- [📄 FB_SeqTimer](FB_SeqTimer-(POU)-GSBF_Common)

<details>
<summary>        📁 <a href="5_Auxiliary-Sequence-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 E_SeqBase](E_SeqBase-(DUT)-GSBF_Common)
- [🔌 ITF_FB_SeqControl](ITF_FB_SeqControl-(ITF)-GSBF_Common)


</details>


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-Simulation-GSBF_Common">Simulation</a></summary>

- [📄 FB_Simulation](FB_Simulation-(POU)-GSBF_Common)


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-StackLight-GSBF_Common">StackLight</a></summary>

- [📄 FB_StackLights](FB_StackLights-(POU)-GSBF_Common)

<details>
<summary>        📁 <a href="5_Auxiliary-StackLight-_Config-GSBF_Common">_Config</a></summary>

- [🔌 ITF_StackLight_Config](ITF_StackLight_Config-(ITF)-GSBF_Common)
- [📄 FB_StackLight_Config](FB_StackLight_Config-(POU)-GSBF_Common)


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-StackLight-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔌 ITF_StackLights](ITF_StackLights-(ITF)-GSBF_Common)


</details>


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-Statistics-GSBF_Common">Statistics</a></summary>

- [📄 FB_RunningTime](FB_RunningTime-(POU)-GSBF_Common)


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-TcpIp-GSBF_Common">TcpIp</a></summary>

- [📄 FB_TcpIp](FB_TcpIp-(POU)-GSBF_Common)
- [📄 FB_TcpIp_UsageExample](FB_TcpIp_UsageExample-(POU)-GSBF_Common)

<details>
<summary>        📁 <a href="5_Auxiliary-TcpIp-_DUTs-GSBF_Common">_DUTs</a></summary>

- [🔷 E_TCP_SeqSend](E_TCP_SeqSend-(DUT)-GSBF_Common)
- [🔷 ST_TCP_SendVariables](ST_TCP_SendVariables-(DUT)-GSBF_Common)


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-TcpIp-TcpIpResponder-GSBF_Common">TcpIpResponder</a></summary>

- [🌐 GVL_TcpIpResponder](GVL_TcpIpResponder-(GVL)-GSBF_Common)
- [🔌 ITF_TcpIp_Responder](ITF_TcpIp_Responder-(ITF)-GSBF_Common)
- [📄 F_sCreateMessage](F_sCreateMessage-(POU)-GSBF_Common)
- [📄 F_sParseBuffer](F_sParseBuffer-(POU)-GSBF_Common)
- [📄 F_sParseMessage](F_sParseMessage-(POU)-GSBF_Common)


</details>


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-Timers-GSBF_Common">Timers</a></summary>

- [📄 FB_FlashPulse](FB_FlashPulse-(POU)-GSBF_Common)
- [📄 FB_TOF_Retentive](FB_TOF_Retentive-(POU)-GSBF_Common)
- [📄 FB_TON_Retentive](FB_TON_Retentive-(POU)-GSBF_Common)


</details>

<details>
<summary>      📁 <a href="5_Auxiliary-XML-GSBF_Common">XML</a></summary>

- [🔷 E_XML_Seq](E_XML_Seq-(DUT)-GSBF_Common)
- [📄 FB_XML](FB_XML-(POU)-GSBF_Common)


</details>


</details>


</details>


</details>

</details>


<details>
<summary>📁 GSBF_License</summary>

  - [📄 GSBF_License Overview](GSBF_License-library)

<details>
<summary>  📁 Code Structure</summary>

<details>
<summary>  📁 <a href="GSBF_License">GVLs</a></summary>

- [🌐 GVL_Constants](GVL_Constants-(GVL)-GSBF_License)
- [🌐 GVL_GSBF_License](GVL_GSBF_License-(GVL)-GSBF_License)
- [🌐 GVL_License](GVL_License-(GVL)-GSBF_License)


</details>

<details>
<summary>  📁 <a href="GSBF_License">POUs</a></summary>


<details>
<summary>    📁 <a href="1_Management_Layer-GSBF_License">1_Management_Layer</a></summary>


<details>
<summary>      📁 <a href="1_Management_Layer-LicenseManagement-GSBF_License">LicenseManagement</a></summary>

- [📄 FB_LicenseManager](FB_LicenseManager-(POU)-GSBF_License)

<details>
<summary>        📁 <a href="1_Management_Layer-LicenseManagement-GSBF_License">DUTs</a></summary>

- [🔷 E_FB_License_ShutDown](E_FB_License_ShutDown-(DUT)-GSBF_License)
- [🔷 E_LicenseNotValidAction](E_LicenseNotValidAction-(DUT)-GSBF_License)
- [🔷 ST_FingerPrint](ST_FingerPrint-(DUT)-GSBF_License)
- [🔷 ST_OemLicense](ST_OemLicense-(DUT)-GSBF_License)


</details>


</details>


</details>


</details>


</details>

</details>


<details>
<summary>📁 GSBF_HMI</summary>

  - [📄 GSBF_HMI Overview](GSBF_HMI-library)

<details>
<summary>  📁 Code Structure</summary>

<details>
<summary>  📁 <a href="GSBF_HMI">DUTs</a></summary>

- [🔷 ST_Parameter_DINT_Hmi](ST_Parameter_DINT_Hmi-(DUT)-GSBF_HMI)
- [🔷 ST_Parameter_INT_Hmi](ST_Parameter_INT_Hmi-(DUT)-GSBF_HMI)
- [🔷 ST_Parameter_LREAL_Hmi](ST_Parameter_LREAL_Hmi-(DUT)-GSBF_HMI)
- [🔷 ST_Parameter_REAL_Hmi](ST_Parameter_REAL_Hmi-(DUT)-GSBF_HMI)
- [🔷 ST_Parameter_UDINT_Hmi](ST_Parameter_UDINT_Hmi-(DUT)-GSBF_HMI)


</details>

<details>
<summary>  📁 <a href="PARAMs-GSBF_HMI">PARAMs</a></summary>

- [🌐 Param_GSBF_AlarmHmi](Param_GSBF_AlarmHmi-(GVL)-GSBF_HMI)


</details>

<details>
<summary>  📁 <a href="GSBF_HMI">POUs</a></summary>


<details>
<summary>    📁 <a href="1_Management_Layer-GSBF_HMI">1_Management_Layer</a></summary>


<details>
<summary>      📁 <a href="1_Management_Layer-MachineControlsManagement-GSBF_HMI">MachineControlsManagement</a></summary>

- [📄 FB_HMI_MachineControlsManager_StartStopMode](FB_HMI_MachineControlsManager_StartStopMode-(POU)-GSBF_HMI)


</details>


</details>

<details>
<summary>    📁 <a href="4_Control_Modules-GSBF_HMI">4_Control_Modules</a></summary>


<details>
<summary>      📁 <a href="4_Control_Modules-HMI_CM_MotorDol-GSBF_HMI">HMI_CM_MotorDol</a></summary>

- [📄 HMI_CM_MotorDol](HMI_CM_MotorDol-(POU)-GSBF_HMI)


</details>

<details>
<summary>      📁 <a href="4_Control_Modules-HMI_CM_MotorDol_AF-GSBF_HMI">HMI_CM_MotorDol_AF</a></summary>

- [📄 HMI_CM_MotorDol_AF](HMI_CM_MotorDol_AF-(POU)-GSBF_HMI)

<details>
<summary>        📁 <a href="4_Control_Modules-HMI_CM_MotorDol_AF-DUT-GSBF_HMI">DUT</a></summary>

- [🔷 ST_HMI_CM_MotorDol_AF_Parameters](ST_HMI_CM_MotorDol_AF_Parameters-(DUT)-GSBF_HMI)
- [🔷 ST_HMI_CM_MotorDol_AF_Values](ST_HMI_CM_MotorDol_AF_Values-(DUT)-GSBF_HMI)


</details>


</details>

<details>
<summary>      📁 <a href="4_Control_Modules-HMI_CM_Servo-GSBF_HMI">HMI_CM_Servo</a></summary>

- [📄 HMI_CM_ServoAX8000](HMI_CM_ServoAX8000-(POU)-GSBF_HMI)

<details>
<summary>        📁 <a href="4_Control_Modules-HMI_CM_Servo-DUT-GSBF_HMI">DUT</a></summary>

- [🔷 E_HMI_CM_Servo_MoveAbsMode_Direction](E_HMI_CM_Servo_MoveAbsMode_Direction-(DUT)-GSBF_HMI)
- [🔷 E_HMI_CM_Servo_Seq_Buttons](E_HMI_CM_Servo_Seq_Buttons-(DUT)-GSBF_HMI)
- [🔷 ST_HMI_CM_Servo_Parameters](ST_HMI_CM_Servo_Parameters-(DUT)-GSBF_HMI)
- [🔷 ST_HMI_CM_Servo_Values](ST_HMI_CM_Servo_Values-(DUT)-GSBF_HMI)


</details>


</details>

<details>
<summary>      📁 <a href="4_Control_Modules-HMI_CM_Valve-GSBF_HMI">HMI_CM_Valve</a></summary>

- [📄 HMI_CM_Valve](HMI_CM_Valve-(POU)-GSBF_HMI)


</details>


</details>

<details>
<summary>    📁 <a href="5_Auxiliary-GSBF_HMI">5_Auxiliary</a></summary>


<details>
<summary>      📁 <a href="5_Auxiliary-HMI-GSBF_HMI">HMI</a></summary>


<details>
<summary>        📁 <a href="5_Auxiliary-HMI-Hmi_Button-GSBF_HMI">Hmi_Button</a></summary>

- [📄 FB_HmiButton](FB_HmiButton-(POU)-GSBF_HMI)

<details>
<summary>          📁 <a href="5_Auxiliary-HMI-Hmi_Button-GSBF_HMI">DUTs</a></summary>

- [🔷 E_Hmi_Color](E_Hmi_Color-(DUT)-GSBF_HMI)
- [🔷 E_HmiButtonType](E_HmiButtonType-(DUT)-GSBF_HMI)
- [🔷 ST_HmiButton](ST_HmiButton-(DUT)-GSBF_HMI)
- [🔷 ST_HmiButtonFromHmi](ST_HmiButtonFromHmi-(DUT)-GSBF_HMI)
- [🔷 ST_HmiButtonToHmi](ST_HmiButtonToHmi-(DUT)-GSBF_HMI)


</details>


</details>

<details>
<summary>        📁 <a href="5_Auxiliary-HMI-Hmi_Led-GSBF_HMI">Hmi_Led</a></summary>

- [📄 FB_HmiLed](FB_HmiLed-(POU)-GSBF_HMI)

<details>
<summary>          📁 <a href="5_Auxiliary-HMI-Hmi_Led-GSBF_HMI">DUTs</a></summary>

- [🔷 ST_HmiLed](ST_HmiLed-(DUT)-GSBF_HMI)
- [🔷 ST_HmiLedtoHmi](ST_HmiLedtoHmi-(DUT)-GSBF_HMI)


</details>


</details>


</details>


</details>


</details>


</details>

</details>


<details>
<summary>📁 GSBF_FlyingSaw</summary>

  - [📄 GSBF_FlyingSaw Overview](GSBF_FlyingSaw-library)

<details>
<summary>  📁 Code Structure</summary>

<details>
<summary>  📁 <a href="GSBF_FlyingSaw">POUs</a></summary>


<details>
<summary>    📁 <a href="4_Control_Modules-GSBF_FlyingSaw">4_Control_Modules</a></summary>


<details>
<summary>      📁 <a href="4_Control_Modules-CM_Servo_FlyingSaw-GSBF_FlyingSaw">CM_Servo_FlyingSaw</a></summary>

- [📄 CM_Servo_FlyingSawAddon](CM_Servo_FlyingSawAddon-(POU)-GSBF_FlyingSaw)


</details>


</details>


</details>


</details>

</details>


<details>
<summary>📁 GSBF_Camming</summary>

  - [📄 GSBF_Camming Overview](GSBF_Camming-library)

<details>
<summary>  📁 Code Structure</summary>

<details>
<summary>  📁 <a href="GSBF_Camming">POUs</a></summary>


<details>
<summary>    📁 <a href="4_Control_Modules-GSBF_Camming">4_Control_Modules</a></summary>


<details>
<summary>      📁 <a href="4_Control_Modules-CM_Servo_Camming-GSBF_Camming">CM_Servo_Camming</a></summary>

- [📄 CM_Servo_CammingAddon](CM_Servo_CammingAddon-(POU)-GSBF_Camming)


</details>


</details>

<details>
<summary>    📁 <a href="5_Auxiliary-GSBF_Camming">5_Auxiliary</a></summary>


<details>
<summary>      📁 <a href="5_Auxiliary-NC-functions-GSBF_Camming">NC functions</a></summary>

- [🔷 E_CalcMasterPos](E_CalcMasterPos-(DUT)-GSBF_Camming)
- [📄 FB_CalcMasterPosFromCamTable](FB_CalcMasterPosFromCamTable-(POU)-GSBF_Camming)
- [📄 FB_CamTableCalcMasterPosition](FB_CamTableCalcMasterPosition-(POU)-GSBF_Camming)


</details>


</details>


</details>


</details>

</details>



---
*Generated: 08-01-2026 17:04 UTC+02:00*
