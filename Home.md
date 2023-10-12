# Welcome to the VirtualDesktopXR wiki!

This program is an implementation of the OpenXR standard for _[Virtual Desktop](https://www.vrdesktop.net/)_ on Windows. It allows you to run OpenXR applications without SteamVR.

#### What if I use Oculus Link?

You are covered too! _VirtualDesktopXR_ detects whether the _Virtual Desktop Streamer_ is running and connected and if it is not, _VirtualDesktopXR_ will attempt to use Oculus Link instead!

## Disclaimers

DISCLAIMER: This runtime is not officially conformant per Khronos standards: it cannot be called "conformant" nor use the OpenXR trademark and logo. However, the runtime passes the majority of OpenXR conformance tests and the reason for not seeking official conformance is the required $30,000 adopter fee.

DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risks.

## Table of Contents

1. [Compatibility](#compatibility)
1. [Setup](#setup)
1. [Troubleshooting](#troubleshooting)
1. [Removal](#removal)
1. [Donate](#donate)

# Compatibility

Before installing, check the compatibility tables below for both hardware and application support.

## Headset compatibility

| Headset | Compatible? |
| --- | --- |
| Oculus Quest 2 | Yes |
| Oculus Quest 3 | Not tested |
| Oculus Quest Pro | Yes |
| Pico Neo 4 | Yes |

## Application compatibility

This list is provisional and based on reports from users. More applications may be supported. Experiment and report your findings! 

| Application | Supported? | Notes |
| --- | --- | --- |
| Autodesk VRED | Yes | |
| Bear Saber | Yes | |
| BeamNG.drive | Yes | |
| Blender | Yes | |
| Bonelab | Yes | |
| Brink Traveler | Not tested | |
| Contractors | Yes | Must start with `-hmd=openxr` command-line parameters |
| Digital Combat Simulator | Yes | DCS has support for OpenXR when using the multi-threaded version<br>If using the single-threaded version, you must start with `--force_OpenXR` command-line parameters |
| Everslaught | Not tested | |
| Enscape 3D | Yes | |
| Flight Simulator 2020 | Yes | |
| Ghosts of Tabor | Yes | Must use Oculus store edition |
| Hubris | Yes| |
| iRacing | Yes | |
| Light Brigade | Not tested | |
| Minecraft for Windows | Broken | Starts in flat-screen |
| Onward | Yes | Must start with `-vrmode oculus` command-line parameters |
| OpenBrush | Yes | |
| ParaView | Yes | |
| Pavlov VR | Yes |
| Phasmophobia | Yes | Must start from Steam with 'Play' button |
| Pistol Whip | Yes | |
| PLAY'A VR Video Player | Yes | |
| Praymod's UEVR injector | Yes | |
| RuinsMagus | Yes | |
| Substance 3D Modeler | Yes | |
| theBlu | Yes | |
| Uberlaufer | Not tested | |
| Universe Sandbox | Yes | |
| Vail | Yes | |
| War Thunder | Yes | |
| Whirligig | Yes | |
| X-Plane 12 | Yes | Must start with `--open_xr` command-line parameters |

---

Other OpenXR tools are supported as well. List of what is known to work or not work so far:

| Application | Supported? | Notes |
| --- | --- | --- |
| OpenXR Toolkit | Yes | |
| Quad-Views-Foveated | Yes | |
| OpenKneeboard | Yes | |
| OpenComposite | Yes | Provided as-is without additional technical support |

# Setup

## Download & installation

**PLEASE DO NOT HOTLINK TO THE DOWNLOAD LINK BELOW - INSTEAD LINK TO THIS PAGE THAT COMES WITH BOTH THE DOWNLOAD LINK AND ALL THE NECESSARY INSTRUCTIONS! THANK YOU.**

**Release is not public yet! Thank you for your patience!**

<!-- **Quick download link:** [VirtualDesktop-OpenXR-1.0.0.msi](https://github.com/mbucchia/Quad-Views-Foveated/releases/download/1.0.0/VirtualDesktop-OpenXR-1.0.0.msi) -->

Download the latest version from the [Releases page](https://github.com/mbucchia/VirtualDesktop-OpenXR/releases). Find the installer program under **Assets**, file `VirtualDesktop-OpenXR-<version>.msi`.

Run the installer and follow the instructions to complete the installation.

**THIS IS NOT A REPLACEMENT FOR THE VIRTUAL DESKTOP STREAMER! YOU MUST STILL DOWNLOAD AND INSTALL THE STREAMER FROM THE [OFFICIAL VIRTUAL DESKTOP WEBSITE](https://www.vrdesktop.net/).**

## Is it working?

**THIS STEP REQUIRES VIRTUAL DESKTOP 1.29.1 OR HIGHER.**

If all went well, you can check if an application is using _VirtualDesktopXR_ by bringing up the _Virtual Desktop_ performance overlay and look for the 'Runtime'. If the value reads 'OpenXR', then it means the application is using _VirtualDesktopXR_.

![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/17b9503c-1f62-4866-9d05-168d5e3a0d42)

# Troubleshooting

1) Make sure that _VirtualDesktopXR_ is set as your OpenXR runtime.

Download the [XR Runtime Picker](https://github.com/rpavlik/xr-picker/releases) ([direct download link](https://github.com/rpavlik/xr-picker/releases/download/2.2.0/xr-picker-2.2.0-windows-build.zip)).

Find the 'VirtualDesktop-OpenXR' runtime and click 'Make active'.

  ![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/18798073-7aca-4148-9724-89f977a56c60)

2) You can join the [OpenXR Toolkit Discord](https://discord.gg/WXFshwMnke) for support, specifically the `#oculus-technical` channel.

**IF YOU DON'T INCLUDE YOUR LOG FILE AND A CLEAR EXPLANATION OF YOUR ISSUE, YOUR MESSAGE WILL BE IGNORED.**

Log file can be found under the `%LocalAppData%\virtualdesktop-openxr` folder: you can copy this string into your File Explorer to be taken directly to the correct folder!

# Removal

You can use 'Add or remove programs' (available from the Start Menu) and uninstall 'Virtual Desktop OpenXR' from there.

  ![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/58fb6944-156f-4a19-9f3e-1228beb4d834)

## Donate

Donations are welcome and totally optional. Please use [my GitHub sponsorship page](https://github.com/sponsors/mbucchia) to make one-time or recurring donations!

Thank you!
