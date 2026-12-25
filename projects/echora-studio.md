[← All projects](../README.md)

<p align="center"><img src="../assets/echora-studio/banner.png" alt="Echora Studio: a voice changer made for gamers"></p>

A Windows voice changer made mainly for gamers. Change your voice live in game chat, Discord or your OBS stream, or record a clip and convert it. Conversion runs on your PC, so your audio isn't uploaded.

![The Live page in Echora Studio](../assets/echora-studio/screenshot.png)

## What it does

- **Live voice:** talk into your mic and your squad hears the new voice, with `Ctrl+Alt+L` to switch it on or off.
- **AI voices:** import RVC models (`.pth` or `.zip`) or train your own offline.
- **21 effect voices:** Deep Giant, Robot Unit, Old Radio and more. These need no model.
- **File conversion:** audio or video in, WAV or MP3 out.
- **Expressions and backgrounds:** whisper, auto-tune, rain, café and others, on top of any voice.
- **Built for voice chat:** soundboard, push-to-talk, echo cancellation and noise reduction.

## Use it responsibly

Only use voices that are yours or that you have permission to use. Don't use it to impersonate real people.

## Credits

Built by **PMG** with **ChatGPT** and **Claude**. It builds on:

- [Applio](https://github.com/IAHispano/Applio), RVC and infer-rvc-python for voice conversion and training
- PyTorch, FastAPI, pywebview, sounddevice and ONNX Runtime
- WebRTC audio processing through LiveKit, and DPDFNet by Ceva for noise reduction
- LibriTTS-R (Koizumi et al., 2023, CC BY 4.0) for voice training speech
- BigSoundBank by Joseph Sardin (CC0) for optional background and soundboard sounds

The source code is private.
