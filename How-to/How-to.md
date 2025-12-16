
<div style="margin-bottom: 12px;">
  <a href="Home" style="text-decoration:none;">⬅️ Back to Home</a>
</div>

<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 30px; border-radius: 12px; margin-bottom: 32px; color: white; text-align: center;">
  <h1 style="margin: 0; color: white; font-size: 32px; font-weight: 600;">📚 How-to Guides</h1>
  <p style="margin: 12px 0 0 0; opacity: 0.9; font-size: 18px;">Comprehensive guides for using and implementing Gain Standard Beckhoff Framework components</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 20px; margin-bottom: 32px; border-radius: 0 8px 8px 0;">
  <div style="display: flex; align-items: center; margin-bottom: 12px;">
    <span style="font-size: 24px; margin-right: 12px;">💡</span>
    <strong style="font-size: 18px;">Quick Access</strong>
  </div>
  <p style="margin: 0; color: #495057;">Click on any guide below to open it with professional styling and easy navigation. Each guide includes step-by-step instructions, code examples, and helpful tips.</p>
</div>


### [How to build a standard sequencer](How-to-build-a-standard-sequencer)

Build a consistent PLC sequencer using `FB_SeqControl`, with patterns for exceptions, CASE layout, and update calls. Includes full pseudo-code and a sub-sequencer example for complex flows.

- Best practices for sequence structure
- Complete pseudo-code with declarations
- Subsequencer pattern (main vs sub)
- Debugging notes

Read the full guide → [How to build a standard sequencer](How-to-build-a-standard-sequencer)

---

### [How to use the logger](How-to-use-the-logger)

Add structured logging with severity levels and route messages to files, TwinCAT output, or event logger via addons. Covers initialization, message building, and practical usage.

- Severity levels and routing
- File/Output/Event logger addons
- Message builder API (`m_InitLog`, `m_Add*Param`, `m_Finish`)

Read the full guide → [How to use the logger](How-to-use-the-logger)

---

### [How to license the GBL libraries](How-to-license-the-GBL-libraries)

End-to-end process for OEM certificate setup and licensing the GBL libraries across environments. Includes request/extend certificate steps and activation at machines.

- Environments: Machine, Engineering, Certificate
- Request/extend OEM certificate (TC0007)
- Create request/response files and activate license

Read the full guide → [How to license the GBL libraries](How-to-license-the-GBL-libraries)

---

### [Alarm management](alarm-management)

Implement alarms using `FB_AlarmHandler` and aggregate states with `FB_AlarmCollector`. Configure severity, delays, and event classes; includes examples for declaration and update.

- Alarm handler setup and configuration
- Alarm collector usage and diagram
- Alarm text and severity handling

Read the full guide → [Alarm management](Alarm-management)

---

### [How to use and configure PackML](How-to-use-and-configure-PackML)

Configure PackML states and modes for modules with synchronization via sub-states. Shows how states invoke unit/EM methods and how to tune constants in `Param_PackML`.

- States and lifecycle methods
- Modes and transitions
- Config options: sub-states and children limits

Read the full guide → [How to use and configure PackML](How-to-use-and-configure-PackML)

---

### [How to change the value of constants in a library (parameter list)](How-to-change-the-value-of-constants-in-a-library-(parameter-list))

Override library constants via the parameter list without modifying library sources. Walkthrough of locating parameters in TwinCAT references and updating values.

- Where to find parameter lists in references
- Editing values under Library parameters

Read the full guide → [Change library constants](How-to-change-the-value-of-constants-in-a-library-(parameter-list))

---

### [How to make the TC EVENT CLASSES compilable in the FB AlarmHandler](How-to-make-the-TC_EVENT_CLASSES-compilable-in-the-FB_AlarmHandler)

Minimal steps to add a required event class (`ecLocation`) in TwinCAT so `FB_AlarmHandler` compiles across projects.

- Create Event Class in Type System
- Name and save workflow

Read the full guide → [TC Event Classes compilable](How-to-make-the-TC_EVENT_CLASSES-compilable-in-the-FB_AlarmHandler)

---

### [How to build a HMI Equipment module](How-to-build-a-HMI-Equipment-module)

Create the HMI side of an Equipment Module using Gain HMI templates. Covers declarations for HMI_CMs and common HMI functions plus how to wire calls in `m_Hmi`.

- Declarations: HMI_CMs and HMI functions
- Calls for Servo, Valve, MotorDOL
- Button/LED examples

Read the full guide → [Build HMI Equipment Module](How-to-build-a-HMI-Equipment-module)

---

### [How to build a HMI function for a manager](How-to-build-a-HMI-function-for-a-manager)

Attach an HMI function to a manager via interfaces (`ITF_Hmi_ModuleBase`, `ITF_CM_*`), enabling control/update methods to be called every cycle.

- HMI and manager requirements
- `m_AddHmi` implementation
- Control and status update calls

Read the full guide → [HMI function for a manager](How-to-build-a-HMI-function-for-a-manager)

---

### [How to build an Equipment Module](How-to-build-an-Equipment-Module)

Step-by-step from template to a working EM: declarations, inputs/outputs, modules, alarms, plus PackML and logic method structure.

- Getting started from `EM_Template`
- Declaration table pattern
- Methods: `_m_Alarms`, `_m_Inputs`, `_m_Outputs`, `_m_Modules`, `_m_Logic`

Read the full guide → [Build an Equipment Module](How-to-build-an-Equipment-Module)

---

### [How to debug a PLC project with GBL libraries](How-to-debug-a-PLC-project-with-GBL-libraries)

Practical tips to inspect alarms, PackML states, and sequencer history directly in TwinCAT while online; includes where to expand managers and collectors.

- Alarm manager and module-level checks
- PackML status manager inspection
- Sequencer step history

Read the full guide → [Debug PLC with GBL](How-to-debug-a-PLC-project-with-GBL-libraries)

---

### [How to use CM Servo with examples](How-to-use-CM_Servo-with-examples)

Hands-on servo control examples with AX8000 integration, HMI hookup, and a sequencer coordinating enable/move/reset flows.

- AX8000 servo setup
- HMI integration and move modes
- Sequencer-driven motion

Read the full guide → [Use CM Servo (examples)](How-to-use-CM_Servo-with-examples)

---



<div style="margin-top: 48px; padding-top: 24px; border-top: 2px solid #e1e5e9; text-align: center; color: #8b949e;">
  <p style="margin: 0; font-size: 14px;">
    <em>Generated: 16-12-2025</em> • 
    <a href="https://github.com/Gain-Automation-Technology/Gain-Standard-Beckhoff-Framework-Internal" style="color: #0969da; text-decoration: none;">View Repository</a>
  </p>
</div>