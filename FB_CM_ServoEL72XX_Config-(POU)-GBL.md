# FB_CM_ServoEL72XX_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/_Config/FB_CM_ServoEL72XX_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/_Config/FB_CM_ServoEL72XX_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_ServoEL72XX_Config {
        +m_AddHmi(): BOOL
        +p_bEnableManualReference
        +p_bMotorHasBrake
        +p_bReqPosAfterReference
    }

    class FB_CM_Servo_Base_Config {
    }

    FB_CM_ServoEL72XX_Config --|> FB_CM_Servo_Base_Config : extends

    class ITF_CM_ServoEL72XX_Config {
        <<interface>>
    }

    FB_CM_ServoEL72XX_Config ..|> ITF_CM_ServoEL72XX_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Servo_Base_Config](FB_CM_Servo_Base_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_ServoEL72XX_Config`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfDtReference` |`ITF_DigitalInput_Config`| `` |  |
| `s_itfAlmServoDrive` |`ITF_AlarmHandler_Config`| `` | Error message from servo drive. Errorcode in s_stHmi. nErrorCode |
| `s_itfAlmRefToLong` |`ITF_AlarmHandler_Config`| `` | The traveling distance is too long at a reference run |
| `s_itfAlmRefRunning` |`ITF_AlarmHandler_Config`| `` |  |
| `s_itfAlmNotRef` |`ITF_AlarmHandler_Config`| `` |  |
| `s_fSetMaxTorque` |`LREAL`| `` | Maximum torque at running in % |
| `s_bMotorHasBrake` |`BOOL`| `` | False motor has no brake, True motor has brake |
| `s_fSetReferenceTorque` |`LREAL`| `` | Torque at reference run in % |
| `s_fSetMaxRefDistance` |`LREAL`| `` | Maximum traveling distance at reference run 0 is alarm disabled |
| `s_tmReferenceTimeOut` |`TIME`| `` | Maximum reference time at reference run t#0s is alarm disabled |
| `s_bReqPosAfterReference` |`BOOL`| `` | Enable requested position after manual reference run |
| `s_fReqPosAfterReference` |`LREAL`| `` | Requested position after manual reference run |
| `s_eSetReferencetype` |[E_CM_Servo_ReferenceSwitchType](E_CM_Servo_ReferenceSwitchType-%28DUT%29-GBL)| `` |  |
| `s_bEnableManualReference` |`BOOL`| `` | Enable button for manual homing |


## Properties

<details>
<summary><strong>p_bEnableManualReference</strong></summary>

```st
PROPERTY p_bEnableManualReference
```

</details>

<details>
<summary><strong>p_bMotorHasBrake</strong></summary>

```st
PROPERTY p_bMotorHasBrake
```

</details>

<details>
<summary><strong>p_bReqPosAfterReference</strong></summary>

```st
PROPERTY p_bReqPosAfterReference
```

</details>

<details>
<summary><strong>p_eSetReferencetype</strong></summary>

```st
PROPERTY p_eSetReferencetype
```

</details>

<details>
<summary><strong>p_fReqPosAfterReference</strong></summary>

```st
PROPERTY p_fReqPosAfterReference
```

</details>

<details>
<summary><strong>p_fSetMaxRefDistance</strong></summary>

```st
PROPERTY p_fSetMaxRefDistance
```

</details>

<details>
<summary><strong>p_fSetMaxTorque</strong></summary>

```st
PROPERTY p_fSetMaxTorque
```

</details>

<details>
<summary><strong>p_fSetReferenceTorque</strong></summary>

```st
PROPERTY p_fSetReferenceTorque
```

</details>

<details>
<summary><strong>p_itfAlmNotRef</strong></summary>

```st
PROPERTY p_itfAlmNotRef
```

</details>

<details>
<summary><strong>p_itfAlmRefRunning</strong></summary>

```st
PROPERTY p_itfAlmRefRunning
```

</details>

<details>
<summary><strong>p_itfAlmRefToLong</strong></summary>

```st
PROPERTY p_itfAlmRefToLong
```

</details>

<details>
<summary><strong>p_itfAlmServoDrive</strong></summary>

```st
PROPERTY p_itfAlmServoDrive
```

</details>

<details>
<summary><strong>p_itfDtReference</strong></summary>

```st
PROPERTY p_itfDtReference
```

</details>

<details>
<summary><strong>p_tmReferenceTimeOut</strong></summary>

```st
PROPERTY p_tmReferenceTimeOut
```

</details>

