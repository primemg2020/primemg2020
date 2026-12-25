[← All projects](../README.md)

<p align="center"><img src="../assets/primefs/banner.png" alt="PrimeFS: find, sort and clean up your files, offline"></p>

A file organizer for Windows with AI search that runs on your PC. You review every plan before files are moved or deleted, and moves can be undone. Version 1.0.

![Browsing a folder in PrimeFS](../assets/primefs/screenshot.png)

## What it does

- **Find photos by describing them,** and search the text inside documents, including scans.
- **Ask in plain words,** such as "files over 2 GB from this month" or "show blue photos".
- **Organize:** rules that sort new files while PrimeFS is open, bulk rename, and copy or move with undo.
- **Free up space:** duplicates, look-alike and blurry photos, junk files, caches and a map of what fills each drive.
- **Photos:** group by person, remove backgrounds, and find private photos you may want to lock away.
- **Lock files** with a password (AES-256).
- **Drives and apps:** drive health, speed test, startup programs and uninstalling.
- **Virus scans** using Microsoft Defender.
- **Music tags:** look up song details online, only after you approve.

An offline switch turns off every feature that uses the internet.

## Credits

Built by **PMG** with **ChatGPT** and **Claude**. It builds on:

- CLIP for photo search, U²-Net for background removal, and Qwen3 for the optional assistant
- PyTorch, Transformers, ONNX Runtime, OpenVINO and llama.cpp
- pywebview, Pillow, psutil, Send2Trash and Mutagen

The source code is private.
