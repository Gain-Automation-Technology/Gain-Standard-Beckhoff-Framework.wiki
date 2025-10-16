<div style="margin-bottom: 12px;">
  <a href="../How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 change the value of constants in a library (parameter list)</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Beckhoff Library - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">



# Introduction #
Constants are used in a library. Some of the constant needs a new value in de project where the library is used. Normally it is not possibly to change these library-constants, but when these library-constants are declared in the library in a parameter list then it is possible to change the value.

# How to change the value of a library constant #
1. In the project, got to _References_.
2. Select the library where the constant is declared.
3. In the file tree of the selected library, go to the parameter list where the constant is declared.
4. Select the parameter list. The available parameters are showed.
5. At the tab _Library parameters_ in the column _Value (editable)_, Set the new value.

![image.png](./.attachments/TwinCat_References_ChangeParameter.png)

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