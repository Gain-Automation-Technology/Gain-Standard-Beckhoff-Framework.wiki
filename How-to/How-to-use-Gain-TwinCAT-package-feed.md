<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 use Gain TwinCAT package feed</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Standard Beckhoff Framework - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

___
## Table Of Contents

- [Introduction](#introduction)
- [Minimal Requirements](#minimal-requirements)
- [How to setup](#how-to-setup)
  - [Install and Setup TwinCAT package manager](#install-and-setup-twincat-package-manager)
  - [Create a GitHUb token](#create-a-github-token)
  - [Add Gain package feed](#add-gain-package-feed)
- [How to use](#how-to-use)
___
# Introduction
The GSBF libraries can be installed using the TwinCAT Package Manager by adding the 'Gain package feed'.

# Minimal Requirements
- TwinCAT Package Manager (GUI) version 2.0.40
- TwinCAT Package Manager (CLI) version 2.4.18
- TwinCAT Build 4026.20.1
- GitHub account

# How to setup

## Install and Setup TwinCAT package manager
See [Beckhoff Information System](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_installation/15698623755.html) for more information.

## Create a GitHUb token
- Go to https://github.com/settings/tokens
- Click "Generate new token (classic)"
  ![image.png](.attachments/Images/setup-gain-package-feed-create-token.png)
- Enter a description, set expiration date, select “read:packages” and press “Generate token” button at the bottum of the page. 
  ![image.png](.attachments/Images/setup-gain-package-feed-edit-token.png)
- Copy the token to a temporarily notepad (needed in later steps) or store the token in a safe place (password manager)

## Add Gain package feed
- Close TwinCAT Package manager UI
- Start an elevated command prompt  (run as administrator)
- Add the Gain feed (replace username and use the github token as password)
    ```
    tcpkg source add -n "Gain" -s "https://nuget.pkg.github.com/Gain-Automation-Technology/index.json" -u "GITHUB_USERNAME" --take 100 --pre
    ```
- Disabled package signatures
    ```
    tcpkg config unset -n verifySignatures
    ```

![image.png](.attachments/Images/setup-gain-package-feed-add-gain-feed.png)

___
# How to use

See [Beckhoff Information System](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_installation/15698623755.html) for more information on how to install, update and uninstall packages.



</div>
---
---