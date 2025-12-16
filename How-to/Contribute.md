# How to Contribute

Thank you for your interest in contributing to the Gain Standard Beckhoff Framework! We welcome contributions from the community to help improve and expand this framework.

## Introduction

The Gain Standard Beckhoff Framework (GSBF) is a modular collection of TwinCAT libraries designed for industrial automation. Contributions can include bug fixes, new features, documentation improvements, code examples, and more.

---

# Contents

- [How to Contribute](#how-to-contribute)
  - [Introduction](#introduction)
- [Contents](#contents)
  - [Ways to Contribute](#ways-to-contribute)
    - [1. Report Bugs](#1-report-bugs)
    - [2. Request Features](#2-request-features)
    - [3. Submit Code (Pull Requests)](#3-submit-code-pull-requests)
      - [3.1 Request Direct Access (optional)](#31-request-direct-access-optional)
      - [3.2 Submit Code Contributions](#32-submit-code-contributions)
      - [3.3 Improve Documentation](#33-improve-documentation)
  - [Coding Standards](#coding-standards)
    - [Naming Conventions](#naming-conventions)
    - [Documentation Requirements](#documentation-requirements)
    - [Code Quality](#code-quality)
  - [Testing](#testing)
  - [License and Copyright](#license-and-copyright)
  - [Getting Help](#getting-help)
  - [Code of Conduct](#code-of-conduct)
  - [Recognition](#recognition)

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

### 2. Request Features
Have an idea for a new feature or enhancement?

- Open a discussion in [GitHub Discussions](https://github.com/Gain-Automation-Technology/Gain-Standard-Beckhoff-Framework/discussions) first to gauge interest and get feedback
- If there's consensus, create a feature request issue with:
  - Clear description of the proposed feature
  - Use case and benefits
  - Any relevant examples or mockups

### 3. Submit Code (Pull Requests)
Most contributors should fork the repo and open pull requests. If you need direct write access (e.g., as a partner or employee), request it via the [Gain website](https://www.gain.nl/).

#### 3.1 Request Direct Access (optional)
- Use the Gain website contact form to request contributor access to the main repositories.
- Mention your organization, project, and the scope of the changes you plan to contribute.

#### 3.2 Submit Code Contributions
We accept pull requests for bug fixes, new features, and improvements.

**Before submitting:**
- Discuss significant changes in GitHub Discussions or Issues first, and link the issue in the PR
- Follow the coding standards and naming conventions (see below)
- Test your changes thoroughly
- Update documentation as needed

**Pull Request Process:**
1. Fork the relevant repository (e.g., GSBF_Common, GSBF_HMI)
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes following the coding standards
4. Commit with clear, descriptive messages: `feat: Add new servo control feature`
5. Push to your fork: `git push origin feature/your-feature-name`
6. Open a Pull Request with a clear scope, linked issue/discussion, and test results

#### 3.3 Improve Documentation
Documentation contributions are highly valued:

- Fix typos or unclear explanations
- Add code examples
- Create How-to guides
- Improve XML documentation comments in code

---

## Coding Standards

### Naming Conventions

The framework follows strict naming conventions for consistency based on the **Gain PLC Software Standard v2.4**.
**Gain PLC Software Standard v2.4** is found on the [Gain PLC Standard](Gain-PLC-Standard) Page.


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
