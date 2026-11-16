<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 license with a Gain license</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Standard Beckhoff Framework - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

## Table Of Contents

- [Introduction](#introduction)
- [Add the following code to FB_Main:](#add-the-following-code-to-fb_main)
- [Copy the Library template files to the twincat folder](#copy-the-library-template-files-to-the-twincat-folder)
- [Configure the license](#configure-the-license)
- [Create a license request file](#create-a-license-request-file)
- [Active the license response file](#active-the-license-response-file)

# Introduction
To use a library in a project the following steps has to be done:
- Add licence GUID to project
- Copy the Library template files to the twincat folder
- Configure the license
- Create a license request file
- Active the license response file

# Add the following code to FB_Main:
```Pascal
// License required input
GVL_GBL_License.g_sFingerPrintGUID := '89A9F3FE-957D-B436-ACA1-E91C8DD62B8F';		// Code gain
```

# Copy the Library template files to the twincat folder
The license templates files (.tmc) must be copies to the directory:
C:\TwinCAT\3.1\CustomConfig\Licenses
When the directory not exist create it.
Currently the following are available:
- GBL1000 default general lib license: [GBL_1000.zip](../Docs/GBL_1000-d3ca11a9-07a6-4a31-b8f3-3f64daff637f.zip)

# Configure the license
After starting of TwinCAT the license is visible in the 'Management license' list

![image.png](.attachments/Images/image-38de1ba7-f729-4ff9-9b30-afdc96bc6009.png)

The license can be selected in the tab 'Add License'. The license is added to the 'Order information' list

![image.png](.attachments/Images/image-1bad1084-1c18-43dc-941e-19d39f2eef0d.png)

Without activation of the license TwinCAT will run for xx time. After this time you get a message and
TwinCAT goes to configuration mode.
At a laptop activation of the license is only possible with a license dongle. Also generating of demo licenses
is not possible on a laptop.

# Create a license request file
To create a license request file select the right provider 'Gain Projects B.V.' and press the 'Generate File' Button.

![image.png](.attachments/Images/image-02fe87b4-fabe-4c50-afcc-44d6a2ebf36b.png)

# Active the license response file
Ask a license response file from the responsible person. After receiving this file load the file with the button
'License Response File'.



</div>
---
---