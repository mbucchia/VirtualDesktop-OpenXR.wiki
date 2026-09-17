> [!WARNING]
> THIS IS UNSUPPORTED EXPERIMENTAL STUFF
> No developer support provided.

Link: [`VDXR-with-DLSS-NR_091626-002.zip`](https://drive.google.com/file/d/1Zf3Lg_qA4fZVq-hN8XLw42FlbLxy5PhS/view?usp=sharing).

Unzip in `C:\Program Files\Virtual Desktop Streamer\OpenXR`. This includes the DLSS5 DLL that works RTX 4000 (and probably older).
Use the python script for GUI to enable/tune params. You can get [Python 3.x from Microsoft Store](https://apps.microsoft.com/detail/9ncvdn91xzqp?hl=en-US&gl=US) and just run `python vdxr_registry_gui.py`.

**NOTE: This is an unsigned DLL, it will not work with games using Anti-Cheat software.**

- Single pass, all parameters available in the GUI (See below)
- For any OpenXR app, regardless of which gfx API (including D3D11 or even OpenGL)
- Will pass down depth buffer if the app provides it
- No motion vectors - that would probably cost another 5-10 FPS - seems stable enough without them so far
- Does fixed foveation

<img width="532" height="357" alt="image" src="https://github.com/user-attachments/assets/cb70bd06-8f98-4f85-9da6-da79067dfde4" />

