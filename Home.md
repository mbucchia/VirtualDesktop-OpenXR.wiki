# Welcome to the VirtualDesktopXR wiki!

_VirtualDesktopXR_ (VDXR) is an open source implementation of the OpenXR standard for _[Virtual Desktop](https://www.vrdesktop.net/)_ on Windows. It allows you to run OpenXR applications without SteamVR.

DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risks.

##### Table of Contents

1. [Compatibility](#compatibility)
1. [Setup](#setup)
1. [Troubleshooting](#troubleshooting)
1. [Donate](#donate)

# Compatibility

See the [[Application Compatibility]] page.

# Setup

***

**VERY IMPORTANT NOTE**

There are two versions of _VirtualDesktopXR_, with very important differences to understand:

- The version bundled with _Virtual Desktop_. This version is installed as part of _Virtual Desktop_ since version 1.29.3. It is the preferred way to get and use _VirtualDesktopXR_. This version is fully integrated with _Virtual Desktop_ and can be activated through the Virtual Desktop settings. This version works exclusively with _Virtual Desktop_ and all the devices that it supports (Quest, Pico).

  ![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/3d376222-665a-42ca-8bfe-40acf06dc1d8)

- The Standalone version. This version may be installed separately from _Virtual Desktop_. It is not as integrated as the bundled version and is not recommended for beginners. The key feature of the Standalone version is that it can also be used with Oculus Link (without Virtual Desktop) as a replacement of the Oculus OpenXR runtime.

Note that the Standalone version is currently not available and should be released by the end of November 2023.
 
***

## Download & installation

_VirtualDesktopXR_ is currently available through the _Virtual Desktop_ BETA.

### For Oculus users

To install the beta version, navigate to the [store page of Virtual Desktop](https://www.meta.com/experiences/2017050365004772/) on the Meta website or phone app. Scroll down to the version number, click it and select the BETA channel.
You will also need to manually install the [Beta Streamer](https://download.vrdesktop.net/files/beta/VirtualDesktop.Streamer.Setup.exe).

  ![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/713df50a-ea74-4dd7-9465-e81efb2cb1ec)

### For Pico users

You can install this Beta by installing the APK from the [GitHub page](https://github.com/guygodin/VirtualDesktop/releases/tag/v1.29.3).
You will also need to manually install the [Beta Streamer](https://download.vrdesktop.net/files/beta/VirtualDesktop.Streamer.Setup.exe).

  ![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/811ae3e8-ccb7-41d7-831d-03cf68de383b)

<!--
**PLEASE DO NOT HOTLINK TO THE DOWNLOAD LINK BELOW - INSTEAD LINK TO THIS PAGE THAT COMES WITH BOTH THE DOWNLOAD LINK AND ALL THE NECESSARY INSTRUCTIONS! THANK YOU.**

**Quick download link:** [VirtualDesktop-OpenXR-1.0.0.msi](https://github.com/mbucchia/Quad-Views-Foveated/releases/download/1.0.0/VirtualDesktop-OpenXR-1.0.0.msi)

Download the latest version from the [Releases page](https://github.com/mbucchia/VirtualDesktop-OpenXR/releases). Find the installer program under **Assets**, file `VirtualDesktop-OpenXR-<version>.msi`.

Run the installer and follow the instructions to complete the installation.
-->

## Is it working?

If all went well, you can check if an application is using _VirtualDesktopXR_ by bringing up the _Virtual Desktop_ performance overlay and look for the 'Runtime'. If the value reads 'VDXR', then it means the application is using _VirtualDesktopXR_.

  ![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/9373ff56-1f2d-4e8c-8c9e-06059664ccad)

<!--
# Running games

When using the "Launch SteamVR" button or running a game from the "Games" tab inside _Virtual Desktop_, **the SteamVR OpenXR runtime will be automatically selected.**

In order to use _VirtualDesktopXR_ instead, you must:

1) Make sure that _VirtualDesktopXR_ is set as your OpenXR runtime. Download the [XR Runtime Picker](https://github.com/rpavlik/xr-picker/releases) ([direct download link](https://github.com/rpavlik/xr-picker/releases/download/2.2.0/xr-picker-2.2.0-windows-build.zip)). Find the 'VirtualDesktop-OpenXR' runtime and click 'Make active'.

  ![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/18798073-7aca-4148-9724-89f977a56c60)

2) Run your game directly from the Windows Desktop, Start Menu, or File Explorer. You may create shortcuts to your games, but please note that certain games require additional parameters when being launched. See the [[Application Compatibility]] page for more information on each specific game.
-->

# Troubleshooting

<!--
- Make sure that _VirtualDesktopXR_ is set as your OpenXR runtime. Download the [XR Runtime Picker](https://github.com/rpavlik/xr-picker/releases) ([direct download link](https://github.com/rpavlik/xr-picker/releases/download/2.2.0/xr-picker-2.2.0-windows-build.zip)). Find the 'VirtualDesktop-OpenXR' runtime and click 'Make active'.

  ![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/18798073-7aca-4148-9724-89f977a56c60)
-->

- Make sure _VirtualDesktopXR_ is selected as the OpenXR runtime in the _Virtual Desktop_ settings.

  ![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/f98412de-dc7c-4d46-b642-3cef65fa9096)

- Make sure your application uses OpenXR! **Supporting OpenXR is a decision made by the developers of each application.** It is not something you can force an application to do if that application was not developed for OpenXR. There is no universal way to tell whether an application can use OpenXR, see the [[Application Compatibility]] page for more information.

- If none of the above helped, you can [file an issue or join our Discord](https://github.com/mbucchia/VirtualDesktop-OpenXR/issues/new/choose) to ask for support.

**IF YOU DON'T INCLUDE YOUR LOG FILE AND A CLEAR EXPLANATION OF YOUR ISSUE, YOUR MESSAGE WILL BE IGNORED.**

Log file can be found under the `%ProgramData%\Virtual Desktop` folder and is named `OpenXR.log`. You can copy this string into your File Explorer to be taken directly to the correct folder!

<!--
# Removal

You can use 'Add or remove programs' (available from the Start Menu) and uninstall 'Virtual Desktop OpenXR' from there.

  ![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/58fb6944-156f-4a19-9f3e-1228beb4d834)
-->

# Donate

Donations are welcome and totally optional. Please use [my GitHub sponsorship page](https://github.com/sponsors/mbucchia) to make one-time or recurring donations!

Thank you!

***
