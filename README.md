# XML's Auto Clicker

A lightweight Windows auto clicker for automating repeated mouse clicks. Set your
interval, pick left, right or middle button, and let it run.

**Version 1.0.0** | Windows 10 and 11, 64-bit

## Download

Get the latest version from the Releases page:

**[Download XML's Auto Clicker](https://github.com/TheRealXML/XMLs-Auto-Clicker/releases/latest/download/XMLsAutoClickerSetup.exe)**

The download is a single setup file, about 50 MB. It is self-contained, so you do
not need to install .NET or any other runtime first.

## Installing

1. Download `XMLsAutoClickerSetup.exe` from the link above.
2. Run it. Windows will ask for permission to make changes to your device, because
   the app installs into Program Files. Click **Yes**.
3. Follow the setup wizard. The default install location is
   `C:\Program Files\XMLsAutoClicker`, which is recommended.
4. Optionally tick **Create a desktop shortcut** on the tasks page.
5. Click **Install**, then **Finish**. Leave the "Launch XML's Auto Clicker" box
   ticked if you want it to start straight away.

After installing, launch the app from the **Start menu** or the desktop shortcut.

## Uninstalling

1. Open **Settings > Apps > Installed apps**.
2. Search for **XML's Auto Clicker**.
3. Click the three dots next to it and choose **Uninstall**.
4. Follow the uninstaller, then confirm the folder `C:\Program Files\XMLsAutoClicker`
   is gone.

You can also uninstall from the Start menu folder created during setup.

## Windows SmartScreen warning

This app is not signed with a commercial code signing certificate, so the first
time you run the installer Windows may show **"Windows protected your PC"**.

To continue, click **More info**, then **Run anyway**.

This warning appears because the installer is unsigned, not because anything was
detected. The full source code is in this repository, so you can read it or build
it yourself if you prefer.

Some antivirus engines also flag auto clickers by default, because they use the
same Windows input APIs as macro and automation tools. If your antivirus
quarantines the file, add an exclusion or build from source.

## Requirements

- Windows 10 or Windows 11
- 64-bit processor
- No .NET installation required (the build is self-contained)
- Administrator rights are needed only to install and uninstall

## What the app does and does not do

- The app itself writes no files, no settings and no registry entries. Your
  configuration is not saved between sessions.
- It does not connect to the internet, phone home, or collect any data.
- The **installer** does write to your PC, as any installer must: it copies files
  into Program Files, creates Start menu and desktop shortcuts, and registers an
  uninstall entry so the app appears in Settings > Apps.

## Building from source

If you would rather not run a downloaded binary:

1. Install the .NET SDK from https://dotnet.microsoft.com/download
2. Clone this repository.
3. **Publish a self-contained build**:
