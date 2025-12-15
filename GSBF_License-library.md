

<div style="margin-bottom: 12px;">
	<a href="PLC-Library-documentation" style="text-decoration:none;">⬅️ Back to PLC Library documentation</a>
</div>

# GSBF_License Library

**Version:** 1.0.0.0

Gain Standard Beckhoff Framwork or GSBF in shorthand. Contains generic building blocks for implementing control software for machine and process installations.

---

## Dependencies


### Library Dependencies


**External Libraries:**
- **Tc2_Standard** (`Tc2_Standard`)
- **Tc2_System** (`Tc2_System`)
- **Tc2_Utilities** (`Tc2_Utilities`)
- **Tc3_Module** (`Tc3_Module`)


### Used By
_No libraries depend on this library._


---

## 📁 Major Categories

### Primary Library Sections
- [📁 1. Management Layer](POUs-1_Management_Layer-GSBF_License)


---

## Structure

<div>
<p><em>Source:</em> <code>D:/a/GSBF_Automation/GSBF_Automation/GSBF_License/GSBF_License</code></p>
<ul>
<li><details><summary>GVLs</summary>
<ul>
<li>GVL_Constants.TcGVL</li>
<li>GVL_GSBF_License.TcGVL</li>
<li>GVL_License.TcGVL</li>
</ul>
</details></li>
<li><details><summary>POUs</summary>
<ul>
<li><details><summary>1_Management_Layer</summary>
<ul>
<li><details><summary>LicenseManagement</summary>
<ul>
<li>FB_LicenseManager.TcPOU</li>
</ul>
<ul>
<li><details><summary>DUTs</summary>
<ul>
<li>E_FB_License_ShutDown.TcDUT</li>
<li>E_LicenseNotValidAction.TcDUT</li>
<li>ST_FingerPrint.TcDUT</li>
<li>ST_OemLicense.TcDUT</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</div>


---

<details><summary><strong>🔧 POUs</strong> (1)</summary>

### Function Blocks (FB)
- [FB_LicenseManager](FB_LicenseManager-(POU)-GSBF_License)

### Functions (FUN)
_No Functions found._

### Programs (PRG)
_No Programs found._

### Other POUs
_No other POUs found._


</details>


---

<details><summary><strong>📊 Data Types (DUTs)</strong> (4)</summary>

### Enumerations (ENUM)
- [E_FB_License_ShutDown](E_FB_License_ShutDown-(DUT)-GSBF_License)
- [E_LicenseNotValidAction](E_LicenseNotValidAction-(DUT)-GSBF_License)

### Structures (STRUCT)
- [ST_FingerPrint](ST_FingerPrint-(DUT)-GSBF_License)
- [ST_OemLicense](ST_OemLicense-(DUT)-GSBF_License)

### Unions (UNION)
_No Unions found._

### Other Data Types
_No other Data Types found._


</details>


</details>


---

<details><summary><strong>🌐 Global Variable Lists (GVLs)</strong> (3)</summary>

- [GVL_Constants](GVL_Constants-(GVL)-GSBF_License)
- [GVL_GSBF_License](GVL_GSBF_License-(GVL)-GSBF_License)
- [GVL_License](GVL_License-(GVL)-GSBF_License)


</details>


</details>

---


## 🔗 Quick Links

- [📄 All POUs Overview](All-POUs)
- [📄 All Data Types Overview](All-Data-Types)
- [📄 All GVLs Overview](All-GVLs)
- [📄 All Interfaces Overview](All-Interfaces)
- [🏠 Return to Home](Home)
- [📚 Library Documentation](PLC-Library-documentation)