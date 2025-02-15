> [!WARNING]
> **WARNING - OPENXR NEEDS YOUR HELP - PLEASE READ AND TAKE ACTION**
> 
> Since 2024, the OpenXR ecosystem on PC is under attack. What you have all enjoyed as a technology to create a better VR experience is in jeopardy and is at the brink of extinction. This attack is led by Meta, through a piece of software called "OVRPlugin". OVRPlugin is a piece of software (a "middleware") published by Meta for integration to Unity and Unreal Engine. OVRPlugin claims to be an OpenXR middleware, however it violates several fundamental principles behind OpenXR. Meta is using OVRPlugin to preclude developer's content (games) from running through OpenXR on any platform other than theirs. This includes blocking applications from running with Virtual Desktop, SteamLink or ALVR's OpenXR support, even if you have a Meta Quest headset. This includes blocking applications from running on your non-Meta headset's OpenXR runtime as well, such as Pimax, Pico, Varjo, Vive, etc. More and more content has become subject to these unwarranted restrictions in the past year.
> 
> **Meta is taking away your ability to enjoy OpenXR content on PC unless you are a customer of their Quest Link platform.**
> 
> YOU MUST ACT NOW to end this hostile take-over and if you wish to continue to benefit from OpenXR and the superior performance and experience that it has provided you on PC.
> 
> 1. If you are a developer, **DO NOT CREATE A UNITY/UNREAL PROJECT WITH META'S OVRPLUGIN**. Your application/game will not work on anything but Quest Link if you do so. You will exclude thousands of end-users from enjoying your content with OpenXR. See the detailed [technical explanation](https://mbucchia.github.io/OpenXR-Toolkit/ovrplugin.html).
> 
> 2. Spread this message. We need as many developers as possible to understand the risks and the damage caused to their content when they use Meta's OVRPlugin. **Repost on X, on Reddit, on forums to raise awareness.** You can link this [technical explanation](https://mbucchia.github.io/OpenXR-Toolkit/ovrplugin.html).
> 
> 3. Reach out to Khronos on social media to denounce Meta's attack. Be sure to mention Meta's OVRPlugin as the culprit. **Be sure to remind Khronos that their mission to create a cross-vendor ecosystem is in jeopardy if they do not take action to end Meta's attack through their OVRPlugin. Mention "GitLab issue 2279" and refer to the [technical explanation](https://mbucchia.github.io/OpenXR-Toolkit/ovrplugin.html)**. You can find a list of Khronos' social media presence at the bottom of [this page](https://www.khronos.org/openxr/), next to "sign up for our newsletter".
> 
> 4. Refrain from purchasing from Meta. **Every dollar that you give Meta is a dollar that Meta is putting to use to obliterate the OpenXR ecosystem on PC**. See a game you like? Buy it on Steam or another store. Do not buy it on the Quest store.
> 
> 
> **IF YOU DO NOT ACT, THE OPENXR ECOSYSTEM ON PC WILL NOT SURVIVE.**
> 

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

![image](https://user-images.githubusercontent.com/69611560/287508401-187b647e-d6ba-459e-b35b-46c623521094.png) 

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
- It can be used with Quest Link Cable/AirLink, Steam Link, Pico Streaming Assistant and Virtual Desktop.
- **It is backed by a large ecosystem of applications and utilities, such as fpsVR or OVR Toolkit, many of which are not available outside of SteamVR.**
- **It has a user-friendly home environment, settings interface and in-game dashboard.**
- It is heavyweight (due to all the features above), occupies a large amount of memory and incurs an additional performance overhead.
- It does not support features such as eye tracking or face tracking.

## VirtualDesktopXR (VDXR)

- This is the (new) OpenXR implementation tailored specifically for Virtual Desktop.
- It can only be used with Virtual Desktop (at this time).
- **It is designed for gaming efficiency and aims at providing maximum performance**.
- **It is lightweight but rich in features (hand, face and eye tracking)**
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

## Download & installation

_VirtualDesktopXR_ is available through the _Virtual Desktop Streamer_ package.

Head to the _[Virtual Desktop](https://www.vrdesktop.net/)_ website and look for the "Wireless version" of _Virtual Desktop_. Follow instructions to install it, be sure to have version 1.29.7 at least!

Open the _Virtual Desktop Streamer_ application, and under settings, select _VirtualDesktopXR_ as the OpenXR runtime.

  ![image](https://user-images.githubusercontent.com/69611560/287508417-ac5f8b27-a12c-40e3-ab3d-903d4d078bb4.png)

## Is it working?

If all went well, you can check if an application is using _VirtualDesktopXR_ by bringing up the _Virtual Desktop_ performance overlay and look for the 'Runtime'. If the value reads 'VDXR', then it means the application is using _VirtualDesktopXR_.

  ![image](https://user-images.githubusercontent.com/69611560/287508435-6ee3ddb0-1d08-4726-accc-1b68668b9d42.png)

# Troubleshooting

- Make sure _VirtualDesktopXR_ is selected as the OpenXR runtime in the _Virtual Desktop_ settings.

  ![image](https://user-images.githubusercontent.com/69611560/287508417-ac5f8b27-a12c-40e3-ab3d-903d4d078bb4.png)

- Make sure your application uses OpenXR! **Supporting OpenXR is a decision made by the developers of each application.** It is not something you can force an application to do if that application was not developed for OpenXR. There is no universal way to tell whether an application can use OpenXR, see the [[Application Compatibility]] page for more information.

- If none of the above helped, you can [file an issue or join our Discord](https://github.com/mbucchia/VirtualDesktop-OpenXR/issues/new/choose) to ask for support.

**IF YOU DON'T INCLUDE YOUR LOG FILE AND A CLEAR EXPLANATION OF YOUR ISSUE, YOUR MESSAGE WILL BE IGNORED.**

Log file can be found under the `%ProgramData%\Virtual Desktop` folder and is named `OpenXR.log`. You can copy this string into your File Explorer to be taken directly to the correct folder!

# Donate

Donations are welcome and totally optional. Please use [my GitHub sponsorship page](https://github.com/sponsors/mbucchia) to make one-time or recurring donations!

Thank you!

***
