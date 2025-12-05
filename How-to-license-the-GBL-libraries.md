<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 license the GBL libraries</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Standard Beckhoff Framework - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

## Table Of Contents

- [Introduction](#introduction)
  - [System environments](#system-environments)
- [How to](#how-to)
  - [Preparing a certificate environment](#preparing-a-certificate-environment)
  - [Preparing an engineering environment](#preparing-an-engineering-environment)
  - [Request a new OEM certificate](#request-a-new-oem-certificate)
  - [Extend an existing OEM certificate](#extend-an-existing-oem-certificate)
  - [License the GBL at a machine](#license-the-gbl-at-a-machine)
    - [Create a license request file at the _engineering environment:_](#create-a-license-request-file-at-the-engineering-environment)
    - [Get a License response file at the _certificate environment:_](#get-a-license-response-file-at-the-certificate-environment)
    - [License activation at the _engineering environment:_](#license-activation-at-the-engineering-environment)
  - [To work at an unlicensed machine](#to-work-at-an-unlicensed-machine)
___
# Introduction
To be able to use the GBL libraries in runtime, a license key is needed. In order to get a license key, a Beckhoff OEM certificate is needed.
The OEM certificate (TC0007) can be requested by Beckhoff and is valid for 2 years. After 2 years a request to Beckhoff is needed to extend the OEM certificate.
Each OEM certificate has its own fingerprint. This fingerprint must be known by Gain.

## System environments
In general there are 3 environments needed for the whole license system:
- _Machine environment_: The TwinCat PLC or license dongle, which is using the GBL libraries, where the license key is being installed.
- _Engineering environment_: A laptop with TwinCat 3 where the machine program is being written by an engineer. This environment has a copy of the '.tmc' file. From this environment a license request file can be made and the license response file can be installed on the _Machine environment_. 
- _Certificate environment_: A laptop with TwinCat 3 where license request files can be signed. This environment has the signed OEM certificate and the '.tmc' file.
___
# How to
## Preparing a certificate environment
- Setup a windows environment with a standard TwinCat 3 installation and add manually [CreateLicense.exe](https://infosys.beckhoff.com/content/1033/tc3_security_management/3298772107.html?id=605646209121331016)
- [Request a new OEM certificate](#request-a-new-oem-certificate)
- Create a license description file in TwinCat 3. 
  - Go to _TwinCat_, _Software Protection..._, tab _Certificates_.
  - Press _Create Template License TMC File..._. 
  - Check [Beckhoff infosys](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_security_management/3297130507.html&id=)(select the "_Creating a license description file for an OEM application license_").
- Place the '.tmc' file in the folder (Create this folder if not existing) _C:\TwinCat\3.1\CustomConfig\Licenses_ at:
  - the _Certificate environment_, 
  - the _Engineering environments_.
- Restart TwinCat 3.

## Preparing an engineering environment
- Setup a windows environment with a standard TwinCat 3 installation.
- Place the '.tmc' file in _C:\TwinCat\3.1\CustomConfig\Licenses_. (Create this folder if not existing). The '.tmc' file was created at [Preparing a certificate environment](#Preparing-a-certificate-environment)
- Restart TwinCat 3.

## Request a new OEM certificate
Follow the procedure at the [Beckhoff website - Creating the "OEM Certificate Request File"](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_security_management/1850044555.html&id=).
- Note that the _OEM name_ is the end customer name, so it is has not 'Gain' in it.
- Note that the _unique name_ is the end customer name, so it is not a Gain email address.

The OEM certificate file and fingerprint to order the TC0007 can be send to _orders@beckhoff.nl_

Beckhoff will check if the requesting company is allowed to receive the OEM certificate.

## Extend an existing OEM certificate
From the [Beckhoff website - Extending an OEM certificate](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_security_management/1850044555.html&id=):

___
<H1  class="heading" style="font-size: 12px;margin: 0px 0px 0.5em;font-family: Arial, Helvetica, sans-serif;font-weight: bold;line-height: 1.1;color: black;text-align: left;font-style: normal;letter-spacing: normal;text-indent: 0px;text-transform: none;white-space: normal;word-spacing: 0px;background-color: rgb(255, 255, 255)">Extending an OEM certificate</H1><DIV  class="textmodule"  id="10803169163" style="color: rgb(0, 0, 0);font-family: Arial, Helvetica, sans-serif;font-size: 12px;font-style: normal;font-weight: 400;letter-spacing: normal;text-align: left;text-indent: 0px;text-transform: none;white-space: normal;word-spacing: 0px;background-color: rgb(255, 255, 255)"><P style="margin: -0.01pt 0px 0.6em">To extend an OEM certificate, the same process applies as for requesting a new certificate. In this case, the certificate must also be ordered (the order numbers for a certificate extension are the same as for a new certificate request).</P><P style="margin: -0.01pt 0px 0.6em">In contrast to a new certificate, you do not generate a new "OEM Certificate Request File" but send your existing certificate to the Beckhoff certificate section for renewal. Please notify us in the email that this is a certificate extension and not a new issue. Otherwise, the same criteria apply regarding the content of the email as for the application for a new certificate.</P><P style="margin: -0.01pt 0px 0.6em">The existing certificate will be re-signed and is then valid for another two years.</P><P style="margin: -0.01pt 0px 0.6em">Since the certificate only receives a new signature, it is fully compatible with the original version.</P></DIV>

____
The OEM certificate file and fingerprint to extend the TC0007 can be send to _orders@beckhoff.nl_

## License the GBL at a machine
### Create a license request file at the _engineering environment:_
In order to create a license request file at the _Engineering environment_, follow the steps at [Beckhoff infosys](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_security_management/3297130507.html&id=) (select the "_Creating License Request Files for an OEM application license_").

### Get a License response file at the _certificate environment:_
Get a License response file by signing the license request file at the _certificate environment_, follow the steps at [Beckhoff infosys](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_security_management/3297130507.html&id=) (select the "_Creating License Response Files for an OEM application license_" and select then the "_Manual creation via the TwinCAT Engineering_").

### License activation at the _engineering environment:_
Activate the license at the _engineering environment_ by importing the License Response File just like any other Beckhoff license key.

## To work at an unlicensed machine
It is possible to use the GBL libraries at a running machine for a limited time. This makes testing at an engineering environment easier. To archive this, the license system needs to know the fingerprint of the OEM certificate by setting the _GVL_GBL_License.g_sFingerPrintGUID_ variable.
For example at the _MAIN_:
```Pascal
GVL_GBL_License.g_sFingerPrintGUID := '12345678-ABCD-EF12-1234-123456789ABC'; // Your company fingerprint
```
Note that the GUID format must be according the example code.

</div>
---
---
---