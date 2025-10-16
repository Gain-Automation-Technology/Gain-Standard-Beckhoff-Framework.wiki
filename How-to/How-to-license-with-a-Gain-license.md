<div style="margin-bottom: 12px;">
  <a href="../How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 license with a Gain license</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Beckhoff Library - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">



#Introduction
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
```structured-text

#Copy the Library template files to the twincat folder
The license templates files (.tmc) must be copies to the directory:
C:\TwinCAT\3.1\CustomConfig\Licenses
When the directory not exist create it.
Currently the following are available:
- GBL1000 default general lib license: [GBL_1000.zip](/.attachments/GBL_1000-d3ca11a9-07a6-4a31-b8f3-3f64daff637f.zip)

#Configure the license
After starting of TwinCAT the license is visible in the 'Management license' list

<div style="background: #fff3cd; border: 1px solid #ffeaa7; border-radius: 6px; padding: 12px; margin: 16px 0;">
  📷 <strong>Image Reference</strong><br>
  <em>This guide contains visual content from the original documentation.<br>
  Please refer to the TwinCAT project or contact the development team for screenshots.</em>
</div>

The license can be selected in the tab 'Add License'. The license is added to the 'Order information' list

<div style="background: #fff3cd; border: 1px solid #ffeaa7; border-radius: 6px; padding: 12px; margin: 16px 0;">
  📷 <strong>Image Reference</strong><br>
  <em>This guide contains visual content from the original documentation.<br>
  Please refer to the TwinCAT project or contact the development team for screenshots.</em>
</div>

Without activation of the license TwinCAT will run for xx time. After this time you get a message and
TwinCAT goes to configuration mode.
At a laptop activation of the license is only possible with a license dongle. Also generating of demo licenses
is not possible on a laptop.

#Create a license request file
To create a license request file select the right provider 'Gain Projects B.V.' and press the 'Generate File' Button.

<div style="background: #fff3cd; border: 1px solid #ffeaa7; border-radius: 6px; padding: 12px; margin: 16px 0;">
  📷 <strong>Image Reference</strong><br>
  <em>This guide contains visual content from the original documentation.<br>
  Please refer to the TwinCAT project or contact the development team for screenshots.</em>
</div>

#Active the license response file
Ask a license response file from the responsible person. After receiving this file load the file with the button
'License Response File'.



</div>

---

<div style="background: #f1f8ff; border: 1px solid #c5d6e8; border-radius: 6px; padding: 16px; margin-top: 32px;">
  <strong>📖 Need more help?</strong><br>
  <ul style="margin: 8px 0 0 0; padding-left: 20px;">
    <li>Check other <a href="../How-to.md">How-to guides</a></li>
    <li>Browse the <a href="../Home.md">library documentation</a></li>
    <li>Review the <a href="../Gain-PLC-Standard.md">PLC standards</a></li>
  </ul>
</div>