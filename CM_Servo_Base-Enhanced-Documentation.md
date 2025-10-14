# ⚙️ CM_Servo_Base - Enhanced Documentation

[![Library Version](https://img.shields.io/badge/Library-GBL%20v2.1.0-blue)](https://github.com/Gain-Automation-Technology/GBL)
[![TwinCAT Version](https://img.shields.io/badge/TwinCAT-3.1.4024-green)](https://www.beckhoff.com/twincat)
[![License](https://img.shields.io/badge/License-Proprietary-red)](https://github.com/Gain-Automation-Technology/GBL/blob/main/LICENSE)
[![Servo Control](https://img.shields.io/badge/Type-Servo%20Control-orange)](https://github.com/Gain-Automation-Technology/GBL)

## 🚀 Quick Start

```pascal
// Initialize servo axis
VAR
    fbServoAxis : CM_Servo_Base;
    stAxis : ST_AxisRef := (sAxisName := 'X_MainAxis');
    bEmergencyOK : BOOL := TRUE;
    fOverride : LREAL := 100.0;
END_VAR

// Basic servo control
fbServoAxis(
    i_stAxisRef := stAxis,
    i_bEmrStopOk := bEmergencyOK,
    i_fOverride := fOverride,
    i_bDisableAxis := FALSE
);

// Enable axis and move to position
IF fbServoAxis.p_bStaReady THEN
    fbServoAxis.m_PowerOn();
    fbServoAxis.m_MoveAbsolute(fPosition := 100.0, fVelocity := 50.0);
END_IF
```

## 📊 Overview

The **CM_Servo_Base** is the foundational control module for servo motor operations in the GBL library, providing:

- ⚡ **Servo Control**: Complete servo axis management with power, positioning, and monitoring
- � **Safety Integration**: Emergency stop handling and motion disable functionality  
- 🎯 **Precise Positioning**: Absolute, relative, and velocity-based movements
- 🔗 **Master-Slave Coupling**: Multi-axis synchronization and electronic gearing
- �️ **Brake Control**: Automatic brake management for servo systems
- 📊 **Status Monitoring**: Real-time position, velocity, torque, and state feedback

## 🔄 Servo State Machine

```mermaid
stateDiagram-v2
    [*] --> PowerOff
    PowerOff --> PoweringOn : m_PowerOn()
    PoweringOn --> Ready : Power Established
    PoweringOn --> Error : Power Fault
    
    Ready --> Moving : Move Command
    Ready --> Homing : m_Home()
    Ready --> Coupled : m_GearIn()
    Ready --> PowerOff : m_PowerOff()
    
    Moving --> Ready : Position Reached
    Moving --> Error : Drive Fault
    Moving --> Stopping : m_Halt() / m_Stop()
    
    Homing --> Ready : Reference Found
    Homing --> Error : Reference Timeout
    
    Coupled --> Ready : m_GearOut()
    Coupled --> SynchronizedMotion : Master Active
    
    SynchronizedMotion --> Coupled : Master Inactive
    
    Stopping --> Ready : Motion Stopped
    
    Error --> Ready : m_Reset() & Fault Cleared
    Error --> [*] : m_EmrStop()
```

## 🏗️ Architecture & Inheritance

```mermaid
classDiagram
    class CM_Encoder {
        <<base class>>
        +i_stAxisRef: ST_AxisRef
        +p_bStaReferenced: BOOL
        +p_fStaActPos: LREAL
        +m_Main(): BOOL
        +m_AddHmi(): BOOL
    }
    
    class CM_Servo_Base {
        +i_bEmrStopOk: BOOL
        +i_fOverride: LREAL
        +i_bDisableForward: BOOL
        +i_bDisableReverse: BOOL
        +i_bDisableAxis: BOOL
        +i_bExtReferenceSignal: BOOL
        --
        +s_iMaster1: ITF_CM_Encoder
        +s_iMaster2: ITF_CM_Encoder
        +s_iMaster3: ITF_CM_Encoder
        +s_iMaster4: ITF_CM_Encoder
        --
        +m_PowerOn(): BOOL
        +m_PowerOff(): BOOL
        +m_MoveAbsolute(): BOOL
        +m_MoveRelative(): BOOL
        +m_MoveVelocity(): BOOL
        +m_Home(): BOOL
        +m_GearIn(): BOOL
        +m_GearOut(): BOOL
        +m_BrakeLock(): BOOL
        +m_BrakeUnLock(): BOOL
        --
        +p_bStaAxisPowerOn: BOOL
        +p_bStaReady: BOOL
        +p_bStaInPos: BOOL
        +p_fStaActTorque: LREAL
        +p_fStaSetPos: LREAL
        +p_fStaSetVelo: LREAL
    }
    
    class ITF_CM_ServoBase {
        <<interface>>
        +m_PowerOn(): BOOL
        +m_MoveAbsolute(): BOOL
        +m_Home(): BOOL
    }
    
    class MC_Power {
        <<TwinCAT FB>>
        +Enable: BOOL
        +Enable_Positive: BOOL
        +Enable_Negative: BOOL
        +Status: BOOL
        +Error: BOOL
    }
    
    CM_Servo_Base --|> CM_Encoder : extends
    CM_Servo_Base ..|> ITF_CM_ServoBase : implements
    CM_Servo_Base --> MC_Power : uses
    CM_Servo_Base --> MC_MoveAbsolute : uses
    CM_Servo_Base --> MC_MoveRelative : uses
```

## 🔗 Related Components

| Component | Purpose | Documentation |
|-----------|---------|---------------|
| `CM_Encoder` | Base encoder functionality | [CM_Encoder Documentation](CM_Encoder-(POU)-GBL.md) |
| `CM_ServoAX5000` | Beckhoff AX5000 servo drive | [CM_ServoAX5000 Documentation](CM_ServoAX5000-(POU)-GBL.md) |
| `CM_ServoAX8000` | Beckhoff AX8000 servo drive | [CM_ServoAX8000 Documentation](CM_ServoAX8000-(POU)-GBL.md) |
| `CM_ServoEL72XX` | EtherCAT servo terminals | [CM_ServoEL72XX Documentation](CM_ServoEL72XX-(POU)-GBL.md) |
| `FB_AlarmHandler` | Alarm management | [FB_AlarmHandler Documentation](FB_AlarmHandler-(POU)-GBL.md) |

## ⚙️ Configuration & Initialization

### Basic Servo Setup
```pascal
VAR
    fbMainAxis : CM_Servo_Base;
    stAxisRef : ST_AxisRef := (
        sAxisName := 'X_MainAxis',
        fPosition := 0.0,
        fVelocity := 0.0,
        fAcceleration := 1000.0,
        fDeceleration := 1000.0
    );
    
    // Safety inputs
    bEmergencyStopOK : BOOL;
    bAxisEnabled : BOOL := TRUE;
    fSpeedOverride : LREAL := 100.0; // 100% speed
END_VAR

// Basic initialization
fbMainAxis(
    i_stAxisRef := stAxisRef,
    i_bEmrStopOk := bEmergencyStopOK,
    i_fOverride := fSpeedOverride,
    i_bDisableAxis := NOT bAxisEnabled
);
```

### Advanced Multi-Master Configuration
```pascal
VAR
    fbSlaveAxis : CM_Servo_Base;
    fbMasterAxis1 : CM_Servo_Base;
    fbMasterAxis2 : CM_Servo_Base;
    
    // Electronic gearing configuration
    fGearRatio1 : LREAL := 2.0;  // 2:1 ratio to master 1
    fGearRatio2 : LREAL := 0.5;  // 1:2 ratio to master 2
END_VAR

// Multi-master coupling setup
fbSlaveAxis.s_iMaster1 := fbMasterAxis1;
fbSlaveAxis.s_iMaster2 := fbMasterAxis2;

// Configure electronic gearing
IF fbSlaveAxis.p_bStaReady AND fbMasterAxis1.p_bStaReady THEN
    fbSlaveAxis.m_GearInMultiMaster(
        fRatioNumerator1 := fGearRatio1,
        fRatioDenominator1 := 1.0,
        fRatioNumerator2 := fGearRatio2,
        fRatioDenominator2 := 1.0
    );
END_IF
```

## 🛠️ Key Methods

### m_PowerOn()
Enables axis power and prepares servo for operation.

**Parameters:**
- Return: `BOOL` - TRUE if power enable sequence initiated successfully

**Example:**
```pascal
IF fbServo.p_bStaReady AND bSystemReady THEN
    IF fbServo.m_PowerOn() THEN
        // Power enable command sent
        bPowerRequested := TRUE;
    END_IF
END_IF

// Check power status
IF fbServo.p_bStaAxisPowerOn THEN
    // Axis is now powered and ready for motion
    bAxisReady := TRUE;
END_IF
```

### m_MoveAbsolute()
Moves axis to absolute target position.

**Parameters:**
- `fPosition` (LREAL) - Target position in engineering units
- `fVelocity` (LREAL) - Maximum velocity for movement
- `fAcceleration` (LREAL) - Acceleration limit (optional)
- `fDeceleration` (LREAL) - Deceleration limit (optional)
- Return: `BOOL` - TRUE if move command accepted

**Example:**
```pascal
// Move to position 150.5mm at 25mm/s
IF fbServo.p_bStaAxisPowerOn AND fbServo.p_bStaReady THEN
    bMoveActive := fbServo.m_MoveAbsolute(
        fPosition := 150.5,
        fVelocity := 25.0,
        fAcceleration := 100.0,
        fDeceleration := 100.0
    );
END_IF

// Check if move completed
IF fbServo.p_bStaInPos AND bMoveActive THEN
    bMoveActive := FALSE;
    // Move completed successfully
END_IF
```

### m_Home()
Executes homing sequence to establish reference position.

**Parameters:**
- Return: `BOOL` - TRUE if homing sequence started

**Homing Modes:**
- **Switch + Zero Pulse**: Most accurate, uses reference switch + encoder Z-pulse
- **Switch Only**: Uses reference switch as reference point
- **External Signal**: Uses `i_bExtReferenceSignal` input

**Example:**
```pascal
// Start homing sequence
IF fbServo.p_bStaAxisPowerOn AND NOT fbServo.p_bStaReferenced THEN
    IF fbServo.m_Home() THEN
        bHomingActive := TRUE;
        tHomingStart := TIME();
    END_IF
END_IF

// Monitor homing progress
IF bHomingActive THEN
    IF fbServo.p_bStaReferenced THEN
        bHomingActive := FALSE;
        // Homing completed successfully
        fHomePosition := fbServo.p_fStaActPos;
    ELSIF (TIME() - tHomingStart) > T#30S THEN
        // Homing timeout
        fbServo.m_Stop();
        bHomingActive := FALSE;
    END_IF
END_IF
```

### m_GearIn() / m_GearOut()
Electronic gearing for master-slave coupling.

**m_GearIn Parameters:**
- `fRatioNumerator` (LREAL) - Gear ratio numerator
- `fRatioDenominator` (LREAL) - Gear ratio denominator
- Return: `BOOL` - TRUE if gearing established

**Example:**
```pascal
// Setup 2:1 gear ratio (slave moves 2x master distance)
VAR
    fbMasterAxis : CM_Servo_Base;
    fbSlaveAxis : CM_Servo_Base;
END_VAR

// Establish coupling
fbSlaveAxis.s_iMaster1 := fbMasterAxis;

IF fbSlaveAxis.p_bStaReady AND fbMasterAxis.p_bStaReady THEN
    bCoupled := fbSlaveAxis.m_GearIn(
        fRatioNumerator := 2.0,
        fRatioDenominator := 1.0
    );
END_IF

// Check coupling status
IF fbSlaveAxis.p_bStaInSynchronizedMotion THEN
    // Axes are now coupled and synchronized
END_IF

// Disconnect coupling
IF bDisconnectRequest THEN
    fbSlaveAxis.m_GearOut();
END_IF
```

## ⚠️ Error Handling & Alarms

| Alarm | Description | Resolution |
|-------|-------------|------------|
| `s_fbAlmServoDrive` | Servo drive error | Check drive status, reset drive if needed |
| `s_fbAlmRefToLong` | Homing distance too long | Check homing parameters and mechanical limits |
| `s_fbAlmPower` | Axis power lost | Verify power supply and enable signals |
| `s_fbAlmRefRunning` | Reference run active | Wait for homing completion or stop if needed |
| `s_fbAlmNotRef` | Axis not referenced | Execute homing sequence before motion |

### Error Recovery Pattern
```pascal
// Check for active alarms
IF fbServo.s_fbAlmServoDrive.q_bActiveAlarm THEN
    CASE fbServo.s_fbAlmServoDrive.q_nAlarmClass OF
        E_AlarmClass.Warning:
            // Log warning but continue operation
            fbLogger.LogWarning('Servo warning: ' + fbServo.s_fbAlmServoDrive.q_sAlarmText);
            
        E_AlarmClass.Error:
            // Stop motion and require reset
            fbServo.m_Stop();
            bManualResetRequired := TRUE;
            
        E_AlarmClass.Critical:
            // Emergency stop and power off
            fbServo.m_EmrStop();
            fbServo.m_PowerOff();
    END_CASE
END_IF

// Reset sequence after error cleared
IF bManualResetRequired AND bOperatorReset THEN
    fbServo.m_Reset();
    IF NOT fbServo.s_fbAlmServoDrive.q_bActiveAlarm THEN
        bManualResetRequired := FALSE;
        // Re-enable axis
        fbServo.m_PowerOn();
    END_IF
END_IF
```

## 📈 Performance & Monitoring

### Real-time Status Properties
```pascal
// Position and motion status
fCurrentPosition := fbServo.p_fStaActPos;       // Actual position
fTargetPosition := fbServo.p_fStaSetPos;        // Commanded position  
fCurrentVelocity := fbServo.p_fStaSetVelo;      // Current velocity
fPositionError := fbServo.p_fStaPosDiff;        // Following error

// Drive status
fActualTorque := fbServo.p_fStaActTorque;       // Current torque output
bInPosition := fbServo.p_bStaInPos;             // At target position
bInTolerance := fbServo.p_bStaInPositionTolerance; // Within position window
bAxisReady := fbServo.p_bStaReady;              // Ready for commands

// Safety status
bPowerOn := fbServo.p_bStaAxisPowerOn;          // Axis powered
bBrakeReleased := fbServo.p_bStaBrakeUnlocked;  // Brake status
eCoupleState := fbServo.p_eStaCoupleState;      // Coupling status
```

### Performance Optimization
1. **Motion Profile Tuning**: Optimize acceleration/deceleration for smooth motion
2. **Following Error**: Monitor `p_fStaPosDiff` to detect mechanical issues
3. **Override Control**: Use `i_fOverride` for runtime speed adjustment
4. **Brake Management**: Automatic brake control reduces wear and improves response

## 🔧 Brake Control System

### Automatic Brake Management
```pascal
// Brake is automatically controlled based on axis state:
// - Locked when axis powered off or in error
// - Released when axis powered and ready for motion

// Force brake control (override automatic)
IF bEmergencyCondition THEN
    fbServo.m_BrakeLock();           // Force brake engagement
ELSIF bMaintenanceMode THEN
    fbServo.m_BrakeUnLock();         // Force brake release for manual positioning
END_IF

// Check brake status
IF fbServo.p_bStaBrakeUnlocked THEN
    // Brake is released, axis can move
    bAxisMovable := TRUE;
ELSE
    // Brake is engaged, axis is mechanically locked
    bAxisMovable := FALSE;
END_IF
```

## 📚 Learning Path

### 👶 Beginner - Getting Started
1. **Servo Basics**: [CM_Encoder Base Class](CM_Encoder-(POU)-GBL.md) - Understanding the foundation
2. **First Steps**: Power on axis and basic status monitoring
3. **Simple Motion**: Absolute positioning with `m_MoveAbsolute()`
4. **Safety**: Emergency stop integration and disable functions

**Practice Project**: Create a simple pick-and-place application with two positions

### 🎓 Intermediate - Advanced Control  
1. **Homing Systems**: [Reference Methods](#m_home) - Different homing strategies
2. **Electronic Gearing**: Master-slave coupling with `m_GearIn()`
3. **Motion Profiles**: Velocity control and superimposed movements
4. **Error Handling**: Comprehensive alarm management and recovery

**Practice Project**: Multi-axis conveyor system with synchronized motion

### 🚀 Advanced - System Integration
1. **Specialized Variants**: [CM_ServoAX5000](CM_ServoAX5000-(POU)-GBL.md), [CM_ServoAX8000](CM_ServoAX8000-(POU)-GBL.md)
2. **Custom Extensions**: Creating derived servo classes for specific applications
3. **Performance Optimization**: Advanced tuning and diagnostics
4. **Multi-Master Systems**: Complex synchronization patterns

**Practice Project**: CNC-style multi-axis interpolated motion system

## 🧪 Testing & Validation

### Unit Test Examples
```pascal
// Test basic power control
PROGRAM PRG_Test_PowerControl
VAR
    fbTestServo : CM_Servo_Base;
    stTestAxis : ST_AxisRef := (sAxisName := 'TestAxis');
    bTestResult : BOOL;
END_VAR

// Test power on sequence
fbTestServo(i_stAxisRef := stTestAxis, i_bEmrStopOk := TRUE);

// Verify initial state
ASSERT(NOT fbTestServo.p_bStaAxisPowerOn, 'Axis should start powered off');

// Test power enable
bTestResult := fbTestServo.m_PowerOn();
ASSERT(bTestResult = TRUE, 'Power on command should be accepted');

// Wait for power establishment (in real test, use timer)
// ASSERT(fbTestServo.p_bStaAxisPowerOn, 'Axis should be powered after command');
```

### Integration Test Pattern
```pascal
// Test complete homing and positioning sequence
PROGRAM PRG_Test_PositioningSequence
VAR
    fbTestServo : CM_Servo_Base;
    eTestPhase : E_TestPhase;
    tTestStart : TIME;
END_VAR

CASE eTestPhase OF
    E_TestPhase.PowerOn:
        IF fbTestServo.m_PowerOn() THEN
            eTestPhase := E_TestPhase.WaitPowerOn;
            tTestStart := TIME();
        END_IF
        
    E_TestPhase.WaitPowerOn:
        IF fbTestServo.p_bStaAxisPowerOn THEN
            eTestPhase := E_TestPhase.StartHoming;
        ELSIF (TIME() - tTestStart) > T#5S THEN
            ASSERT(FALSE, 'Power on timeout');
        END_IF
        
    E_TestPhase.StartHoming:
        IF fbTestServo.m_Home() THEN
            eTestPhase := E_TestPhase.WaitHoming;
            tTestStart := TIME();
        END_IF
        
    E_TestPhase.WaitHoming:
        IF fbTestServo.p_bStaReferenced THEN
            eTestPhase := E_TestPhase.MoveToPosition;
        ELSIF (TIME() - tTestStart) > T#30S THEN
            ASSERT(FALSE, 'Homing timeout');
        END_IF
        
    E_TestPhase.MoveToPosition:
        IF fbTestServo.m_MoveAbsolute(fPosition := 100.0, fVelocity := 50.0) THEN
            eTestPhase := E_TestPhase.WaitInPosition;
            tTestStart := TIME();
        END_IF
        
    E_TestPhase.WaitInPosition:
        IF fbTestServo.p_bStaInPos THEN
            // Test completed successfully
            ASSERT(ABS(fbTestServo.p_fStaActPos - 100.0) < 0.1, 'Position accuracy check');
            eTestPhase := E_TestPhase.TestComplete;
        ELSIF (TIME() - tTestStart) > T#10S THEN
            ASSERT(FALSE, 'Move timeout');
        END_IF
END_CASE
```

## 📋 Troubleshooting Guide

### Common Issues & Solutions

**Q: Axis won't power on**
- **Check**: Emergency stop status (`i_bEmrStopOk`)
- **Check**: Axis disable signal (`i_bDisableAxis`)  
- **Check**: Drive hardware status and wiring
- **Solution**: Verify all safety signals are TRUE and drive is operational

**Q: Homing fails or times out**  
- **Check**: Reference switch wiring and functionality
- **Check**: Mechanical travel limits and obstructions
- **Check**: Homing parameters in axis configuration
- **Solution**: Test reference switch manually, verify mechanical setup

**Q: Position following errors**
- **Check**: Servo tuning parameters (Kp, Ki, Kd)
- **Check**: Mechanical backlash or binding
- **Check**: Motion profile speeds vs. servo capabilities
- **Solution**: Re-tune servo parameters, reduce motion speeds

**Q: Electronic gearing not working**
- **Check**: Master axis is powered and referenced
- **Check**: Gear ratio calculations
- **Check**: Both axes are in Ready state before coupling
- **Solution**: Verify master status, check ratio math

### Diagnostic Code Examples
```pascal
// Comprehensive servo diagnostics
PROGRAM PRG_ServoService
VAR
    fbServo : CM_Servo_Base;
    stDiagnostics : ST_ServoDiagnostics;
END_VAR

// Collect diagnostic data
stDiagnostics.bPowerOn := fbServo.p_bStaAxisPowerOn;
stDiagnostics.bReferenced := fbServo.p_bStaReferenced;
stDiagnostics.bReady := fbServo.p_bStaReady;
stDiagnostics.bInPosition := fbServo.p_bStaInPos;
stDiagnostics.fActualPosition := fbServo.p_fStaActPos;
stDiagnostics.fCommandedPosition := fbServo.p_fStaSetPos;
stDiagnostics.fFollowingError := fbServo.p_fStaPosDiff;
stDiagnostics.fActualTorque := fbServo.p_fStaActTorque;
stDiagnostics.eCoupleState := fbServo.p_eStaCoupleState;

// Log to HMI or file for analysis
fbLogger.LogInfo(CONCAT('Servo Status: Pos=', LREAL_TO_STRING(stDiagnostics.fActualPosition),
                        ' Err=', LREAL_TO_STRING(stDiagnostics.fFollowingError),
                        ' Torque=', LREAL_TO_STRING(stDiagnostics.fActualTorque)));

// Performance monitoring
IF ABS(stDiagnostics.fFollowingError) > 1.0 THEN
    fbAlarmFollowingError.m_SetAlarm('High following error detected');
END_IF

IF ABS(stDiagnostics.fActualTorque) > 80.0 THEN
    fbAlarmHighTorque.m_SetAlarm('High torque load detected');
END_IF
```

## 📊 Version History & Compatibility

| Version | Date | Key Changes | Compatibility |
|---------|------|-------------|---------------|
| v1.0.0 | 2023-01-15 | Initial CM_Servo_Base implementation | TwinCAT 3.1.4022+ |
| v1.1.0 | 2023-03-20 | Added multi-master gearing support | TwinCAT 3.1.4022+ |
| v1.2.0 | 2023-06-10 | Enhanced brake control and safety features | TwinCAT 3.1.4024+ |
| v2.0.0 | 2023-09-15 | Refactored state machine and error handling | TwinCAT 3.1.4024+ |
| v2.1.0 | 2024-01-20 | **Current** - Added advanced diagnostics and performance monitoring | TwinCAT 3.1.4024+ |

### Migration Notes
- **v1.x → v2.0**: State machine changes require code review for error handling
- **v2.0 → v2.1**: Backward compatible, new diagnostic features available

## 🔗 References & Related Documentation

### Core Documentation
- **[CM_Encoder Base Class](CM_Encoder-(POU)-GBL.md)** - Foundation encoder functionality
- **[Main GBL Library](GBL-library.md)** - Complete library overview
- **[All Servo Components](All-POUs.md#servo-components)** - Related servo modules

### Specialized Servo Variants
- **[CM_ServoAX5000](CM_ServoAX5000-(POU)-GBL.md)** - Beckhoff AX5000 series integration
- **[CM_ServoAX8000](CM_ServoAX8000-(POU)-GBL.md)** - Beckhoff AX8000 series with advanced features  
- **[CM_ServoEL72XX](CM_ServoEL72XX-(POU)-GBL.md)** - EtherCAT servo terminal integration
- **[CM_ServoStepper](CM_ServoStepper-(POU)-GBL.md)** - Stepper motor control variant

### Advanced Motion Control
- **[CM_Servo_CammingAddon](CM_Servo_CammingAddon-(POU)-GBL_Camming.md)** - Electronic cam integration
- **[CM_Servo_FlyingSawAddon](CM_Servo_FlyingSawAddon-(POU)-GBL_FlyingSaw.md)** - Flying saw/cutting applications
- **[CM_Servo_CaAddon](CM_Servo_CaAddon-(POU)-GBL_XTS.md)** - XTS linear motor systems

### Support Resources
- **[How-to Guides](How-to.md)** - Step-by-step implementation examples
- **[Data Types Reference](All-Data-Types.md)** - Complete type definitions
- **[Troubleshooting Guide](Troubleshooting.md)** - Common issues and solutions

---
*⚙️ This enhanced documentation demonstrates modern servo control documentation patterns for the CM_Servo_Base function block. Compare with the [standard documentation](CM_Servo_Base-(POU)-GBL.md) to see the differences in presentation and depth.*