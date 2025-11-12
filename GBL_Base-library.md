
<div style="margin-bottom: 12px;">
	<a href="PLC-Library-documentation" style="text-decoration:none;">⬅️ Back to PLC Library documentation</a>
</div>

# GBL_Base Library

**Version:** 1.4.1.0


---

## Dependencies


### Library Dependencies


**External Libraries:**
- **Tc2_Standard** (`Tc2_Standard`)
- **Tc2_System** (`Tc2_System`)
- **Tc2_Utilities** (`Tc2_Utilities`)
- **Tc3_Module** (`Tc3_Module`)


### Used By
The following libraries depend on this library:
- **GBL**


---

## Structure

<div>
<p><em>Source:</em> <code>D:/a/Gain-Beckhoff-Library-v2/Gain-Beckhoff-Library-v2/GBL_Base/GBL_Base</code></p>
<ul>
<li><details><summary>GVLs</summary>
<ul>
<li>GVL_Constants.TcGVL</li>
<li>GVL_GBL_License.TcGVL</li>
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

## 📁 Major Categories

### Primary Library Sections
- [📁 1. Management Layer](POUs-1_Management_Layer-GBL_Base)


---

<details><summary><strong>🔧 POUs</strong> (1)</summary>

### Function Blocks (FB)
- [FB_LicenseManager](FB_LicenseManager-(POU)-GBL_Base)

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
- [E_FB_License_ShutDown](E_FB_License_ShutDown-(DUT)-GBL_Base)
- [E_LicenseNotValidAction](E_LicenseNotValidAction-(DUT)-GBL_Base)

### Structures (STRUCT)
- [ST_FingerPrint](ST_FingerPrint-(DUT)-GBL_Base)
- [ST_OemLicense](ST_OemLicense-(DUT)-GBL_Base)

### Unions (UNION)
_No Unions found._

### Other Data Types
_No other Data Types found._


 </details>

---

<details><summary><strong>🌐 Global Variable Lists (GVLs)</strong> (3)</summary>

- [GVL_Constants](GVL_Constants-(GVL)-GBL_Base)
- [GVL_GBL_License](GVL_GBL_License-(GVL)-GBL_Base)
- [GVL_License](GVL_License-(GVL)-GBL_Base)


 </details>

---


 </details>

---


## 🔗 Quick Links

- [📄 All POUs Overview](POUs)
- [📄 All Data Types Overview](Data-Types)
- [🏠 Return to Home](Home)
- [📚 Library Documentation](PLC-Library-documentation)