[← All projects](../README.md)

<p align="center"><img src="../assets/primeforge/banner.png" alt="PrimeForge: local AI image studio, powered by ComfyUI"></p>

A local studio for editing and generating images with AI, built with Gradio on top of ComfyUI. It runs on Windows, on its own or through Pinokio. Version 1.0.

## Preview

**Frames:** save a copy as a Polaroid, film strip, phone photo or clean border.

![The Frames tool showing a picture as a Polaroid](../assets/primeforge/frames.png)

**Model wheel:** press Tab to switch between model families and presets.

![The model wheel with its model and preset groups](../assets/primeforge/wheel.png)

| Image edit | Pose Maker | Camera filters |
|---|---|---|
| ![Image edit with a picture and a written instruction](../assets/primeforge/edit.png) | ![Pose Maker with a running stick figure](../assets/primeforge/pose.png) | ![Camera filter cards for framing, angle, camera and lens](../assets/primeforge/camera.png) |
| Add a picture and describe the change. | Drag the joints or start from a ready-made pose. | Pick the framing, angle, camera and lens. |

## What it does

- **Edit and generate** with FLUX.3 Klein, FLUX.2 Klein, MOSS Image Edit, MiniMax H3 Image, Bria FIBO 2.0, Qwen Image Edit, Krea 2 Edit and Z-Image Turbo.
- **Studio tools:** Character Sheet, Pose Maker, Dress Try-On, character and head swap, Retouch and Frames.
- **Upscale and enhance** pictures and videos.
- **Presets** for prompts, lighting, expressions and camera shots, plus your own.
- **Queue and history** for many jobs, with before and after comparison.
- **Model browser** for installed models, Civitai downloads, updates and LoRA guides.
- **Local language models** that improve prompts or describe a picture.
- **Low VRAM modes** and live GPU and memory readings.

Some models and tools are experimental.

## Credits

Built by **PMG** with **ChatGPT** and **Claude**. It builds on:

- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) as the image engine
- Gradio for the interface, and Pinokio for one-click launching
- Models by Black Forest Labs (FLUX), MiniMax, Bria, Qwen, Krea and the MOSS, Z-Image and SeedVR2 teams
- [video2dlssnr](https://github.com/DaniilSokolyuk/video2dlssnr), [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes), [comfyui-krea2edit](https://github.com/lbouaraba/comfyui-krea2edit) and [SeedVarianceEnhancer](https://github.com/ChangeTheConstants/SeedVarianceEnhancer), downloaded from their own pages
- Camera shot presets adapted from Camera Prompts Generator by EternalDivineSpark (MIT License, © 2025 demon4932)
- The truck progress marker was inspired by [jh3y's CodePen](https://codepen.io/jh3y/pen/MWzwamV)

Each model has its own licence. PrimeForge is an independent project and isn't affiliated with any of them.

The source code is private.
