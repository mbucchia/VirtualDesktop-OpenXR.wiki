> [!WARNING]
> **THIS IS UNSUPPORTED EXPERIMENTAL STUFF**
> 
> **No developer support provided.**

What it does:
- Single pass, all parameters available in the GUI (see further below)
- For any **OpenXR app**, regardless of which gfx API (including D3D11 or even OpenGL)
- Will pass down depth buffer if the app provides it
- No motion vectors - that would probably cost another 5-10 FPS - seems stable enough without them so far
- Does fixed foveation

> [!WARNING]
> This is an unsigned DLL, it will not work with games using Anti-Cheat software.

# Installing

Link: [`VDXR-with-DLSS-NR_091626-002.zip`](https://drive.google.com/file/d/1Zf3Lg_qA4fZVq-hN8XLw42FlbLxy5PhS/view?usp=sharing).

Unzip in `C:\Program Files\Virtual Desktop Streamer\OpenXR`. This includes the DLSS5 DLL that works RTX 4000 (and probably older).
Use the python script for GUI to enable/tune params. You can get [Python 3.x from Microsoft Store](https://apps.microsoft.com/detail/9ncvdn91xzqp?hl=en-US&gl=US) and just run `python vdxr_registry_gui.py` (see more details below).

> [!WARNING]
> The files will get erased when you re-install/update Virtual Desktop.

# Creating shortcut to the UI

If you're not really tech savyy and didn't follow the Python bit above, here's a quick way to make it work. Right click on the `vdxr_registry_gui.py` file, then _Create Shortcut_. Then right click on the created shortcut file, then _Properties_. In the _Target_ text box, add `python ` at the very beginning with a separating space before the `C:\...` path and leave the rest unchanged. Then click _OK_.

<img width="301" height="401" alt="image" src="https://github.com/user-attachments/assets/39fcbfb2-e62d-469e-b3ca-479e39c8628a" />

You can now double-click the shortcut to open the UI. You will need to approve the elevation/administrator prompt.

<img width="532" height="357" alt="image" src="https://github.com/user-attachments/assets/cb70bd06-8f98-4f85-9da6-da79067dfde4" />
