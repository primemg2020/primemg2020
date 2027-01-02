[← All projects](../README.md)

<p align="center"><img src="../assets/primefs/banner.png" alt="PrimeFS: find, sort and clean up your files, offline"></p>

A file organizer for Windows with AI search that runs on your PC. You review every plan before files are moved or deleted, and moves can be undone. Version 1.0.

![Browsing a folder in PrimeFS](../assets/primefs/screenshot.png)

## Optimus, the assistant

Optimus lives in the corner of PrimeFS. Tell him what you need and he finds, selects, sorts and organizes files. Before anything is moved or deleted, you review it.

![Asking Optimus for photos over a certain size](../assets/primefs/optimus-chat.png)

- **Works right away** with built-in commands, such as "show photos bigger than 5 MB", "find duplicates", "storage" and "undo".
- **Understands more with Qwen3,** an optional AI model that runs on your PC. See below.
- **Opens folders and pages** in PrimeFS when you ask.

### Qwen3, his optional AI brain

Without a model, Optimus understands a set of built-in commands. Add [Qwen3](https://huggingface.co/Qwen), an open AI model, and you can ask in your own words:

- "files over 2 GB from this month"
- "any big videos in my downloads?" He opens Downloads, then shows the big videos.
- "only PNG files"

| Model | Download | Good for |
|---|---|---|
| **Qwen3 4B** | about 2.5 GB | Fast. A good choice for most PCs |
| **Qwen3 8B** | about 5 GB | Better answers. Best with 8 GB of graphics memory |
| **Qwen3 14B** | about 9 GB | Best answers, but slower |

- **Runs on your PC.** Once it's downloaded, it works offline.
- **Uses your graphics card if it can,** or the processor if not.
- **Not included in PrimeFS.** You download the size you want in Settings. The first one also downloads the engine that runs it, about 0.7 GB.
- **Easy to switch off.** Say "off" in the chat to free its memory. The built-in commands keep working.

### His personality

He reacts to what's going on. He's happy when a task finishes, sad when one fails, and falls asleep when nothing happens for a while. Pet him, tickle him or shake him and see.

![Ten of Optimus's faces: hello, laughing, loved, thinking, cool, asleep, crying, dizzy, grumpy and wink](../assets/primefs/optimus-faces.png)

Drop him in the bin and he cries, then peeks out now and then. Press Alt+O and he drives back in as a truck and transforms. There's also a 15-second mini game, Catch Optimus. You can hide him or turn him off in Settings.

![Optimus drives in as a truck and transforms](../assets/primefs/optimus-arrives.png)

## What it does

**Find**
- **AI Gallery:** describe a photo to find it, or find photos similar to one you pick.
- **Documents:** search the text inside PDF and Office files, including scans.
- **People:** group photos by person.

**Organize**
- **Auto-Organize:** your own rules sort new files while PrimeFS is open. It can also suggest rules based on the files in a folder, such as screenshots, invoices or PDFs.
- **Bulk Rename:** rename many files and see every new name first.
- **Collect Files and Folder Merger:** bring files from similar folders together.
- **History:** every copy, move and rename is saved, and can be undone while the files are still there.

**Clean up**
- **Duplicates:** finds identical files, even with different names.
- **Photo Cleanup:** look-alikes, blurry photos and screenshots.
- **Free Up Space and Cleaner:** a map of what fills each drive, junk files and app caches.
- **Large Files and Empty Folders:** quick lists of both.

| Duplicates | Photo Cleanup |
|---|---|
| ![Duplicate photos grouped together](../assets/primefs/duplicates.png) | ![Look-alike photos side by side](../assets/primefs/photo-cleanup.png) |

**Protect**
- **Locked Files:** encrypt files with a password (AES-256).
- **Private Photos:** find photos you may want to lock away.
- **File Shredder:** erase files so they can't be restored.
- **Virus Scan:** uses Microsoft Defender.
- **Backup Check:** shows what's missing or different in a backup folder.

**More**
- **BG Remover:** cut the background out of pictures.
- **Drives and Apps:** drive health, speed test, startup programs and uninstalling.
- **Music:** look up song details online, only after you approve.

An offline switch turns off every feature that uses the internet.

## Credits

Built by **PMG** with **ChatGPT** and **Claude**. It builds on:

- CLIP for photo search, U²-Net for background removal, and Qwen3 for the optional assistant
- PyTorch, Transformers, ONNX Runtime, OpenVINO and llama.cpp
- pywebview, Pillow, psutil, Send2Trash and Mutagen

The source code is private.
