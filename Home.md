# Welcome to the VirtualDesktopXR (VDXR) wiki!

_VirtualDesktopXR_ (VDXR) is an open source implementation of the OpenXR standard for _[Virtual Desktop](https://www.vrdesktop.net/)_ on Windows. It allows you to run OpenXR applications without SteamVR.

DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risks.

##### Table of Contents

1. [What is it, and why do I want it?](#what-is-it-and-why-do-i-want-it)
1. [Compatibility](#compatibility)
1. [Setup](#setup)
1. [Troubleshooting](#troubleshooting)
1. [Donate](#donate)

# What is it, and why do I want it?

OpenXR is the new standard for developing VR applications. It is the successor of OpenVR (the standard set by SteamVR) and OVR (the vendor-specific interface defined by Meta/Oculus).

**OpenXR is not software**, it is not something you "install" on your PC. It is not something you "choose to use" with your applications or games. The **developer of your application or game** chooses whether they will use OpenXR as a standard when developing their application. You, the **end user** then chooses which implementation of OpenXR you will use on your PC.

![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/7ba865e6-55d2-46cd-92e2-d59e4bdf3ee3)

How to choose which implementation of OpenXR (or "OpenXR runtime") I should use?

It depends on a lot of things... Here are some pointers below.

---

## Oculus OpenXR (available for Meta Quest headsets only)

- This is the OpenXR implementation from Meta.
- It can only be used with Quest Link Cable/AirLink, it cannot be used with Virtual Desktop.
- **It is lightweight but rich in features (hand, face, eye and body tracking)**
  - Certain features are blocked behind Developer mode, which can be inconvenient for users.

## SteamVR OpenXR

- This is the OpenXR implementation from Valve, which universally works with any headset compatible with SteamVR.
- It can be used with Quest Link Cable/AirLink, Pico Streaming Assistant and Virtual Desktop.
- **It is backed by a large ecosystem of applications and utilities, such as fpsVR or OVR Toolkit, many of which are not available outside of SteamVR.**
- **It has a user-friendly home environment, settings interface and in-game dashboard.**
- It is heavyweight (due to all the features above), occupies a large amount of memory and incurs an additional performance overhead.
- It does not support features such as eye tracking or face tracking.

## VirtualDesktopXR (VDXR)

- This is the (new) OpenXR implementation tailored specifically for Virtual Desktop.
- It can only be used with Virtual Desktop (at this time).
- **It is designed for gaming efficiency and aims at providing maximum performance**.
- It is lightweight but rich in features (face and eye tracking)
  - None of the features are hidden from you, even if you are not a developer.
- It is open-source, which means the community can contribute to its development or learn from its implementation.

---

In a nutshell.

| I want... | I should use... |
| --- | --- |
| Maximum performance in OpenXR games with Virtual Desktop | VirtualDesktopXR |
| Face and eye tracking in supported applications with Virtual Desktop | VirtualDesktopXR |
| My user-friendly home environment and dashboard | SteamVR OpenXR |
| My utilities such as fpsVR or OVR Toolkit | SteamVR OpenXR |
| To use Quest Link Cable/AirLink | Oculus OpenXR or SteamVR OpenXR |

# Compatibility

## Headsets

_VirtualDesktopXR_ works with all headsets supported by **the Wireless version of Virtual Desktop**.

| Headset | Supported? |
| --- | --- |
| Meta Quest | Yes* |
| Meta Quest 2 | Yes |
| Meta Quest Pro | Yes |
| Meta Quest 3 | Yes |
| Pico Neo 3 | Yes |
| Pico 4 | Yes |
| HTC Vive Focus 3 | Yes* |
| HTC Vive XR Elite | Yes* |

(*) Not tested by the developer.

## Applications

See the [[Application Compatibility]] page.

# Setup

***

**VERY IMPORTANT NOTE**

There are two versions of _VirtualDesktopXR_, with very important differences to understand:

- The version bundled with _Virtual Desktop_. This version is installed as part of _Virtual Desktop_ since version 1.29.3. It is the preferred way to get and use _VirtualDesktopXR_. This version is fully integrated with _Virtual Desktop_ and can be activated through the Virtual Desktop settings. This version works exclusively with _Virtual Desktop_ and all the devices that it supports (Quest, Pico...).

- The Standalone version. This version may be installed separately from _Virtual Desktop_. It is not as integrated as the bundled version and is not recommended for beginners. The key feature of the Standalone version is that it can also be used with Oculus Link (without Virtual Desktop) as a replacement of the Oculus OpenXR runtime.

Note: the Standalone version is currently not available and should be released by the end of November 2023.
 
***

## Download & installation

_VirtualDesktopXR_ is currently available through the _Virtual Desktop_ BETA.

### For Oculus users

To install the beta version, navigate to the [store page of Virtual Desktop](https://www.meta.com/experiences/2017050365004772/) on the Meta website or phone app. Scroll down to the version number, click it and select the BETA channel.
You will also need to manually install the [Beta Streamer](https://download.vrdesktop.net/files/beta/VirtualDesktop.Streamer.Setup.exe).

  ![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/713df50a-ea74-4dd7-9465-e81efb2cb1ec)

### For Pico users

You can install this Beta by installing the APK from the [GitHub page](https://github.com/guygodin/VirtualDesktop/releases).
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
