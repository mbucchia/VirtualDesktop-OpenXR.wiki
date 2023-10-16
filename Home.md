# Welcome to the VirtualDesktopXR wiki!

This program is an implementation of the OpenXR standard for _[Virtual Desktop](https://www.vrdesktop.net/)_ on Windows. It allows you to run OpenXR applications without SteamVR.

**What if I use Oculus Link?**

You are covered too! _VirtualDesktopXR_ detects whether the _Virtual Desktop Streamer_ is running and connected and if it is not, _VirtualDesktopXR_ will attempt to use Oculus Link instead!

DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risks.

##### Table of Contents

1. [Compatibility](#compatibility)
1. [Setup](#setup)
1. [Running games](#running-games)
1. [Troubleshooting](#troubleshooting)
1. [Removal](#removal)
1. [Donate](#donate)

# Compatibility

Before installing, check the compatibility tables below for both hardware and application support.

## Headset compatibility

| Headset | Compatible? |
| --- | --- |
| Oculus Quest 2 | Yes |
| Oculus Quest 3 | Yes |
| Oculus Quest Pro | Yes |
| Pico Neo 4 | Yes |

**About Oculus Link?**

_VirtualDesktopXR_ detects whether the _Virtual Desktop Streamer_ is running and connected and if it is not, _VirtualDesktopXR_ will attempt to use Oculus Link instead. Note that when using Oculus Link, eye/face tracking is not supported.

## Application compatibility

See the [[Application Compatibility]] page.

# Setup

## Download & installation
<!--
**PLEASE DO NOT HOTLINK TO THE DOWNLOAD LINK BELOW - INSTEAD LINK TO THIS PAGE THAT COMES WITH BOTH THE DOWNLOAD LINK AND ALL THE NECESSARY INSTRUCTIONS! THANK YOU.**
-->
**RELEASE IS NOT PUBLIC YET! Thank you for your patience!** This page is only available for private beta testers.

<!-- **Quick download link:** [VirtualDesktop-OpenXR-1.0.0.msi](https://github.com/mbucchia/Quad-Views-Foveated/releases/download/1.0.0/VirtualDesktop-OpenXR-1.0.0.msi)

Download the latest version from the [Releases page](https://github.com/mbucchia/VirtualDesktop-OpenXR/releases). Find the installer program under **Assets**, file `VirtualDesktop-OpenXR-<version>.msi`.

Run the installer and follow the instructions to complete the installation.

**THIS IS NOT A REPLACEMENT FOR THE VIRTUAL DESKTOP STREAMER! YOU MUST STILL DOWNLOAD AND INSTALL THE STREAMER FROM THE [OFFICIAL VIRTUAL DESKTOP WEBSITE](https://www.vrdesktop.net/).**

## Is it working?

**THIS VISUAL INDICATOR IS ONLY AVAILABLE WITH VIRTUAL DESKTOP 1.29.1 OR HIGHER.**

If all went well, you can check if an application is using _VirtualDesktopXR_ by bringing up the _Virtual Desktop_ performance overlay and look for the 'Runtime'. If the value reads 'OpenXR', then it means the application is using _VirtualDesktopXR_.

![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/17b9503c-1f62-4866-9d05-168d5e3a0d42)
-->

# Running games

When using the "Launch SteamVR" button or running a game from the "Games" tab inside _Virtual Desktop_, **the SteamVR OpenXR runtime will be automatically selected.**

In order to use _VirtualDesktopXR_ instead, you must:

1) Make sure that _VirtualDesktopXR_ is set as your OpenXR runtime. Download the [XR Runtime Picker](https://github.com/rpavlik/xr-picker/releases) ([direct download link](https://github.com/rpavlik/xr-picker/releases/download/2.2.0/xr-picker-2.2.0-windows-build.zip)). Find the 'VirtualDesktop-OpenXR' runtime and click 'Make active'.

  ![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/18798073-7aca-4148-9724-89f977a56c60)

2) Run your game directly from the Windows Desktop, Start Menu, or File Explorer. You may create shortcuts to your games, but please note that certain games require additional parameters when being launched. See the [[Application Compatibility]] page for more information on each specific game.
 
# Troubleshooting

1) Make sure that _VirtualDesktopXR_ is set as your OpenXR runtime. Download the [XR Runtime Picker](https://github.com/rpavlik/xr-picker/releases) ([direct download link](https://github.com/rpavlik/xr-picker/releases/download/2.2.0/xr-picker-2.2.0-windows-build.zip)). Find the 'VirtualDesktop-OpenXR' runtime and click 'Make active'.

  ![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/18798073-7aca-4148-9724-89f977a56c60)

2) Make sure your application uses OpenXR! **Supporting OpenXR is a decision made by the developers of each application.** It is not something you can force an application to do if that application was not developed for OpenXR. There is no universal way to tell whether an application can use OpenXR, see the [[Application Compatibility]] page for more information.

3) If none of the above helped, you can [file an issue or join our Discord](https://github.com/mbucchia/VirtualDesktop-OpenXR/issues/new/choose) to ask for support.

**IF YOU DON'T INCLUDE YOUR LOG FILE AND A CLEAR EXPLANATION OF YOUR ISSUE, YOUR MESSAGE WILL BE IGNORED.**

Log file can be found under the `%LocalAppData%\virtualdesktop-openxr` folder: you can copy this string into your File Explorer to be taken directly to the correct folder!

# Removal

You can use 'Add or remove programs' (available from the Start Menu) and uninstall 'Virtual Desktop OpenXR' from there.

  ![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/58fb6944-156f-4a19-9f3e-1228beb4d834)

## Donate

Donations are welcome and totally optional. Please use [my GitHub sponsorship page](https://github.com/sponsors/mbucchia) to make one-time or recurring donations!

Thank you!
