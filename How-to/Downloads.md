# How to Download
The GSBF libraries can be installed and used in the following ways:
1. [Download compiled library files](#arrow_heading_down-compiled-libraries)
2. [Installation with TwinCAT Package Manager](#package-twincat-package-manager)
3. [Add source code as referenced project](#link-source-code)


### Available GSBF Libraries
- **GSBF_Common** - Core framework with base classes and utilities
- **GSBF_License** - License management components
- **GSBF_HMI** - Human-Machine Interface components
- **GSBF_Camming** - Electronic camming features
- **GSBF_FlyingSaw** - Flying saw functionality
- **GSBF_XTS** - Beckhoff XTS (eXtended Transport System) integration

---

## ⤵️ Compiled Libraries

The compiled GSBF libraries are available for download from the public Gain Standard Beckhoff Framework repository. Once downloaded, these libraries can be installed to your system and added to your project via the [Library Repository](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_plc_intro/4218300427.html).

**[Download Compiled Libraries](https://github.com/Gain-Automation-Technology/Gain-Standard-Beckhoff-Framework)**

---

## 📦 TwinCAT Package Manager
The GSBF libraries are also available for the [TwinCAT Package Manager](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_installation/15698623755.html). Follow the steps below to configure the TwinCAT Package Manager to use the GSBF packages.


  <details><summary><b>1. Create a GitHub token</b></summary>

  - Go to https://github.com/settings/tokens
  - Click "Generate new token (classic)"
  - Enter a description, set expiration date, select “read:packages” and press “Generate token” button at the bottum of the page. 
  - Copy the token to a temporarily notepad (needed in later steps) or store the token in a safe place (password manager)

  <img src=".attachments/Images/setup-gain-package-feed-edit-token.png" style="width:50%; height:auto;">

  </details><details><summary><b>2. Add the GSBF package feed</b></summary>

  - Close TwinCAT Package manager UI
  - Start an elevated command prompt (run as administrator)
  - Add the package feed (replace username and use the github token as password)
    ```
    tcpkg source add -n "Gain" -s "https://nuget.pkg.github.com/Gain-Automation-Technology/index.json" -u "GITHUB_USERNAME" --take 100 --pre
    ```
  - Disable package signatures
    ```
    tcpkg config unset -n verifySignatures
    ```
  ![image.png](.attachments/Images/setup-gain-package-feed-add-gain-feed.png)

  </details><details><summary><b>3. Install GSBF packages</b></summary>

  See [Beckhoff Information System](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_installation/15698623755.html) for more information on how to install, update and uninstall packages.

  </details>

<b>Minimal requirements:</b>
  - TwinCAT Package Manager (GUI) version 2.0.40
  - TwinCAT Package Manager (CLI) version 2.4.18
  - TwinCAT Build 4026.20

---

## :link: Source Code

:unlock: If you want to work with the source code or contribute to GSBF, please [contact us](mailto:GSBF@gain.nl) for licensing and support.


The following GSBF library projects can cloned and added as [referenced projects](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_plc_intro/12051858443.html) to your TwinCAT project:
- **[GSBF_Common](https://github.com/Gain-Automation-Technology/GSBF_Common)** 
- **[GSBF_HMI](https://github.com/Gain-Automation-Technology/GSBF_HMI)**
- **[GSBF_Camming](https://github.com/Gain-Automation-Technology/GSBF_Camming)**
- **[GSBF_FlyingSaw](https://github.com/Gain-Automation-Technology/GSBF_FlyingSaw)**

---

## 📘 Example Project

To see GSBF in action, download the Example Project which demonstrates how to use the framework in a real-world scenario:

**[Example Project Repository](https://github.com/Gain-Automation-Technology/ExampleProject)**

The Example Project includes:
- Complete working TwinCAT solutions
- Best practices for structuring automation projects
- Integration examples with GSBF libraries
- HMI demonstrations

---