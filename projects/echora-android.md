[← All projects](../README.md)

<p align="center"><img src="../assets/echora-android/banner.png" alt="Echora for Android: funny voice messages for your squad"></p>

A voice changer made mainly for gamers, for sending voice messages to your squad. Record your voice or open a file, change it, and send it to Telegram, WhatsApp, Instagram or any app in the share menu. The voice is changed on your phone. Version 1.7.0.

<p align="center">
<img src="../assets/echora-android/voices.png" width="260" alt="Choosing a voice"> <img src="../assets/echora-android/studio.png" width="260" alt="Recording and tuning a voice">
</p>
<p align="center"><sub>Screenshots are from an early version.</sub></p>

## What it does

- **21 effect voices,** from Deep Giant to Helium Balloon.
- **AI voices** trained in [Echora Studio](echora-studio.md), running on the phone itself.
- **Expressions, backgrounds and a soundboard.**
- **Noise cancelling** that keeps laughs and shouts.
- **Floating panel** to record and send from inside another app.
- **The right format for each app,** such as voice notes for Telegram and WhatsApp.

Android doesn't let apps change your voice during calls or live game chat, so this app is for recorded messages. For live voice in games, use [Echora Studio](echora-studio.md) on a PC.

## Use it responsibly

Only use voices that are yours or that you have permission to use. Don't use it to impersonate real people.

## Credits

Built by **PMG** with **ChatGPT** and **Claude**, using Kotlin and Jetpack Compose. It builds on:

- RVC, HuBERT and ONNX Runtime for the AI voices
- FCPE for pitch tracking, taught from RMVPE
- LibriTTS-R (CC BY 4.0) for training speech
- BigSoundBank by Joseph Sardin (CC0) for optional real sounds

The source code is private.
