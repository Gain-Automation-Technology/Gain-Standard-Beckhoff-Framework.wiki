# How to Contribute

Thank you for your interest in contributing to the Gain Standard Beckhoff Framework! We welcome contributions from the community to help improve and expand this framework.

## Introduction

The Gain Standard Beckhoff Framework (GSBF) is a modular collection of TwinCAT libraries designed for industrial automation. Contributions can include bug fixes, new features, documentation improvements, code examples, and more.

---

## Ways to Contribute

### 1. Report Bugs
If you encounter a bug or unexpected behavior:

- Check the [GitHub Issues](https://github.com/Gain-Automation-Technology/Gain-Standard-Beckhoff-Framework/issues) to see if it's already been reported
- If not, create a new issue with:
  - A clear, descriptive title
  - Steps to reproduce the problem
  - Expected vs actual behavior
  - TwinCAT version and library version
  - Code snippets or screenshots if applicable

### 2. Request Features
Have an idea for a new feature or enhancement?

- Open a discussion in [GitHub Discussions](https://github.com/Gain-Automation-Technology/Gain-Standard-Beckhoff-Framework/discussions) first to gauge interest and get feedback
- If there's consensus, create a feature request issue with:
  - Clear description of the proposed feature
  - Use case and benefits
  - Any relevant examples or mockups

### 3. Submit Code Contributions
We accept pull requests for bug fixes, new features, and improvements.

**Before submitting:**
- Discuss significant changes in GitHub Discussions or Issues first
- Follow the coding standards and naming conventions (see below)
- Test your changes thoroughly
- Update documentation as needed

**Pull Request Process:**
1. Fork the relevant repository (e.g., GSBF_Common, GSBF_HMI)
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes following the coding standards
4. Commit with clear, descriptive messages: `feat: Add new servo control feature`
5. Push to your fork: `git push origin feature/your-feature-name`
6. Open a Pull Request with a detailed description

### 4. Improve Documentation
Documentation contributions are highly valued:

- Fix typos or unclear explanations
- Add code examples
- Create How-to guides
- Improve XML documentation comments in code

---

## Coding Standards

### Naming Conventions

The framework follows strict naming conventions for consistency based on the **Gain PLC Software Standard v2.4**.

#### Object Naming (POU's)

All programmable objects must use **PascalCasing** with a type prefix:

| Prefix | Object Type | Example |
|--------|-------------|---------|
| `PRG_` | Program | `PRG_Main` |
| `FB_` | Function Block | `FB_TcpIp`, `FB_System` |
| `F_` | Function | `F_fLimit`, `F_sParseMessage` |
| `CM_` | Control Module | `CM_Servo`, `CM_Motor_Base` |
| `EM_` | Equipment Module | `EM_Conveyor`, `EM_Station` |
| `UN_` | Unit | `UN_ProductionLine` |
| `ST_` | Structure/UDT | `ST_Config`, `ST_IPv4Addr` |
| `E_` | Enumeration | `E_CM_Mode`, `E_Alarm_Severity` |
| `ITF_` | Interface | `ITF_CM_Motor`, `ITF_Alarm` |
| `GVL_` | Global Variable List | `GVL_Constants` |
| `DB_` | Data Block | `DB_Constants` |

#### Object Extensions

| Prefix | Description | Access |
|--------|-------------|--------|
| `m_` | Method | Public (external/internal) |
| `_m_` | Method | Private/Protected (internal only) |
| `p_` | Property | Public (external/internal) |
| `_p_` | Property | Private/Protected (internal only) |
| `a_` | Action | Public (external/internal) |
| `_a_` | Action | Private (internal only) |

#### Variable Naming

Variables must include both **scope** and **type** prefixes:

**Scope Prefixes:**

| Prefix | Scope | Description |
|--------|-------|-------------|
| `I_` | Hardware input | Physical input parameter |
| `Q_` | Hardware output | Physical output parameter |
| `i_` | Input parameter | Function/FB/Program input |
| `q_` | Output parameter | Function/FB/Program output |
| `iq_` | InOut parameter | Function/FB/Program in-out |
| `g_` | Global variable | Global scope |
| `s_` | Local variable | Static (with memory) |
| `t_` | Temporary variable | Local (no memory) |
| `c_` | Constant | Local or global constant |

**Type Prefixes:**

| Prefix | Data Type | Examples |
|--------|-----------|----------|
| `b` | Boolean/Bit | `i_bEnable`, `s_bRunning` |
| `n` | Integer types | `i_nSpeed`, `s_nCounter` |
| `f` | Real/LReal | `i_fVelocity`, `s_fPosition` |
| `s` | String | `i_sMessage`, `s_sFileName` |
| `tm` | Time | `i_tmTimeout`, `c_tmCycleTime` |
| `dt` | Date/DateTime | `s_dtStartTime` |
| `p` | Pointer | `i_pstConfig` |
| `a` | Array | `s_anValues`, `g_acmMotors` |
| `r` | Reference | `i_rfbController` |
| `x` | Any type | `i_xValue` |

**Instance Prefixes:**

| Prefix | Instance Type | Example |
|--------|---------------|---------|
| `fb` | Function Block instance | `s_fbTimer` |
| `cm` | Control Module instance | `s_cmMotorM101` |
| `em` | Equipment Module instance | `s_emConveyor` |
| `un` | Unit instance | `s_unStation1` |
| `st` | Structure instance | `s_stConfig` |
| `e` | Enumeration instance | `s_eUnitStatus` |
| `itf` | Interface reference | `i_itfAlarm` |

**Standard Component Prefixes:**

| Prefix | Component | Example |
|--------|-----------|---------|
| `rs` | Reset-Set | `s_rsEnable` |
| `sr` | Set-Reset | `s_srLatch` |
| `ton` | On-Delay Timer | `s_tonReady` |
| `tof` | Off-Delay Timer | `s_tofDelay` |
| `osr` | Rising Edge Trigger | `s_osrResetButton` |
| `osf` | Falling Edge Trigger | `s_osfStopButton` |
| `cu` | Counter Up | `s_cuCycles` |
| `cd` | Counter Down | `s_cdRetries` |
| `cud` | Counter Up-Down | `s_cudPosition` |

**Standard Abbreviations:**

| Abbreviation | Meaning |
|--------------|---------|
| `Act` | Actual |
| `Alm` | Alarm |
| `Alw` | Allow |
| `Cfg` | Configuration |
| `Cmd` | Command |
| `Err` | Error |
| `Ilck` | Interlock |
| `Req` | Request |
| `Set` | Setting |
| `Sta` | Status |
| `Wrn` | Warning |

**Complete Variable Examples:**
- `i_bReqStart` - Input, Boolean, Request to Start
- `q_bAlwStart` - Output, Boolean, Allowed to Start
- `s_tonStandstill` - Static, Timer On-Delay, Standstill
- `s_cmMotorM101` - Static, Control Module instance, Motor M101
- `g_acmConveyors` - Global, Array of Control Modules, Conveyors
- `i_nCfgMaxRetries` - Input, Integer, Configuration Max Retries
- `s_fActPosition` - Static, Real, Actual Position

### ISA-88 Hierarchy

The framework follows the ISA-88 hierarchical equipment model:

```
POUs/
├── 1_Management_Layer/       # High-level orchestration
├── 2_Units/                  # Production units (PackML)
├── 3_Equipment_Modules/      # Equipment modules
├── 4_Control_Modules/        # Low-level control
└── 5_Auxiliary/              # Helper functions
```

Place new POUs in the appropriate folder based on their role.

### Documentation Requirements

All POUs, methods, properties, and data types must include XML documentation:

```iecst
(* This is a summary description of the function block.
It explains what the FB does at a high level.
*)
FUNCTION_BLOCK FB_Example
VAR_INPUT
	i_bEnable : BOOL;  // Enable the function block
END_VAR
```

For methods:
```iecst
(* This method initializes the component.
Call this before the first execution cycle.
Returns TRUE when initialization is complete.
*)
METHOD PUBLIC Initialize : BOOL
```

### Code Quality

- Follow IEC 61131-3 best practices
- Use meaningful variable and method names
- Keep methods focused and concise (single responsibility)
- Avoid hard-coded values; use parameters or constants
- Include error handling where appropriate
- Write state machines using standard patterns (PackML for units)

---

## Testing

Before submitting a pull request:

1. **Build Verification**: Ensure the library compiles without errors or warnings
2. **Functional Testing**: Test your changes in a real or simulated TwinCAT environment
3. **Backward Compatibility**: Verify existing code still works with your changes
4. **Documentation**: Update wiki documentation if interfaces or behavior change

---

## License and Copyright

By contributing to the Gain Standard Beckhoff Framework, you agree that:

- Your contributions will be licensed under the same license as the project
- You have the right to submit the contribution
- Gain Automation Technology may use, modify, and distribute your contributions

---

## Getting Help

Need help with your contribution?

- **Discussions**: Ask questions in [GitHub Discussions](https://github.com/Gain-Automation-Technology/Gain-Standard-Beckhoff-Framework/discussions)
- **Issues**: Report problems in [GitHub Issues](https://github.com/Gain-Automation-Technology/Gain-Standard-Beckhoff-Framework/issues)
- **Email**: Contact Gain Automation Technology through [gain.nl](https://www.gain.nl/)

---

## Code of Conduct

We are committed to providing a welcoming and inclusive environment for all contributors. Please:

- Be respectful and professional in all interactions
- Provide constructive feedback
- Focus on what is best for the community and the framework
- Accept that maintainers have final say on contributions

---

## Recognition

Contributors who submit accepted pull requests will be recognized in:
- The project's release notes
- The contributors section (if applicable)

Thank you for helping make the Gain Standard Beckhoff Framework better! 🎉
