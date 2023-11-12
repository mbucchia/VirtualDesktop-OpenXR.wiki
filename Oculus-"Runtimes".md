This page provides additional information for those wanting to understand more about how applications are using the Oculus software or Virtual Desktop and how to take advantage of all the options offered to you.

# What is an API?

An Application Programming Interface (API) is a set of data structures and functions that provide a way for a developer to program the user of a functionality (here, access to a Virtual Reality device).

For example, an API may define how a programmer will retrieve the head tracking information from your VR headset, or how they will present a rendered image to the display panel in the headset.

There can be multiple distinct API providing the same functionality, or a subset/superset of the same functionality.

Typically, end users do not know and do not care about the API used by developers. However in the world of PCVR, this notion becomes important due to the large variability in functionality and performance of each API, or in fact, each runtime implementing the API (see further below).

An API is not a piece of software. It is not a program that you can install or use on your computer. Instead, the runtime is the software.

Example: the accelerator and brake pedals of your car can be considered an API. They give the driver a way to operate the car. However, they may be built in a different way under the hood, depending on the brand and type of your car.

# What is a runtime?

A runtime is a component that provides a functionality during execution of a program ("at run(ning) time", when your program is "running"). Often, a runtime will expose a functionality to other applications, via an API (see above).

There can be multiple runtimes implementing the same API, and the choice of which runtime to use for a specific API may or may not be left to you.

The runtime is the piece of software installed on your machine by yourself or a vendor to provide a functionality.

Example: the set of electrical, hydraulics or pneumatics components controlled by the accelerator and brake pedals of your car can be seen as the runtime implementing your pedals' (the API) functionalities.

# A picture of the ecosystem

![image](https://github.com/mbucchia/VirtualDesktop-OpenXR/assets/69611560/4a208f01-a043-4639-9fce-a37b0fb00d45)

# "Oculus mode" aka OVR

- This is the original API and runtime developed by Meta (then Oculus) for the Oculus Rift headsets. It was later updated for Oculus Quest.
- The API is tailored specifically for Oculus devices. It only includes functionality proper to the Oculus headsets.

- It is now obsolete and not recommended for any new applications. In fact, Meta will not allow new applications using OVR to be published in their store.

# OpenVR

# OpenXR
