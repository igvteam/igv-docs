<!---
The page title should not go in the menu
-->
<p class="page-title"> Installing IGV on Windows </p> 

Windows may warn you when you download and run the IGV installer. This is expected for a new release. Windows
flags any installer that has not yet been downloaded by many people, and the warnings will stop appearing once
the release has been in use for a while. IGV is safe to install provided you downloaded it from igv.org.

## Warnings

You may see up to three warning prompts. Not everyone sees all of them.

**1. Your browser warns about the download**
<br>
Microsoft Edge may say the file "_isn't commonly downloaded_" and hold it back.

1. Open the Downloads list (Ctrl+J) and hover over the IGV installer.
2. Click the three dots (**…**) and choose **Keep**.
3. In the box that appears, click **Show more**, then **Keep anyway**.

Other browsers may show a similar message with a **Keep** option.

**2. Windows protected your PC**
<br>
When you run the installer, a blue window may say that Microsoft Defender SmartScreen prevented an
unrecognized app from starting.

1. Click **More info**.
2. Click **Run anyway**.

If there is no **Run anyway** button, see the section on "If you cannot get past the warnings" below.

**3. Do you want to allow this app to make changes to your device?**
<br>
This is the normal Windows prompt for any installer. Click **Yes**. If it asks for an administrator password
you do not have, you will need help from your IT department.

## If you cannot get past the warnings

If there is **no "Run anyway" button, or the installer is blocked outright**, your computer is probably managed by your
  institution, or has Windows 11 Smart App Control turned on. Ask your IT department to allow the IGV
  installer. We do not recommend turning off Smart App Control yourself, since it cannot be turned back on
  without resetting Windows.

You can **try unblocking the file** by right-clicking the installer, then choose **Properties**, tick **Unblock** at the
  bottom of the General tab, click **OK**, and then run the installer again.

## Checking your download

To confirm the file is the one we published, open PowerShell in your Downloads folder and run:

```
Get-FileHash IGV_Win_3.0.0-WithJava-installer.exe
```

The result should match the SHA-256 value shown next to the download button.
