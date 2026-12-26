# H3 Studio Lite (`v4.3.0`)

Make videos and pictures with **MiniMax H3** in ComfyUI, by chatting to an agent or by hand. New here? Open **START HERE.html**.

- **Chat:** say what you want. The agent fills in the page, writes the script, shows you how it plays and renders when you say yes.
- **By hand:** type an idea, press **Write**, read or change the script, press **Render**.

It opens as a Windows app (`H3 Agent.exe`), in any browser (`/h3agent`), on your phone, or inside ComfyUI as two nodes: **H3 Studio** and **H3 Agent**. They all show the same thing.

## What you can make

| | |
|---|---|
| **Text to video** | A video from words alone |
| **Picture to video** | Your picture starts moving |
| **Reference to video** | Your own people, places and things in a new scene |
| **Extend** | Carry an existing video on |
| **Swap** | Put someone into a video |
| **Film** | Several clips telling one story. Redo any single clip, then combine |
| **Music video** | Clips cut and lip-synced to a song |
| **Photo** | Still pictures with H3 Image, Qwen or Ideogram |

## What's in the menu

- **Setup:** the idea, the people, and every dial: length, shape, light, talking, director.
- **Script:** the whole script, to read, copy or edit.
- **Camera:** every camera move as a card. Describe the shot in the chat and the cards fill in, or build them yourself.
- **Ref Bank, Wardrobe, Pose and Dance:** save people, places, outfits, poses and dances, and use them in anything.
- **Edit:** trim, join and reorder videos, change the colours and sound, add a song.
- **Upscale:** make finished videos bigger and sharper, one or a whole folder.
- **Web, Library, Files, Personas, Phone:** a browser, everything you've made, sending files between phone and PC, and who you're chatting to.

## Install

1. Put this folder at `ComfyUI/custom_nodes/H3Studio-Lite/` and restart ComfyUI. Small helpers install themselves.
2. Get your AI working: the app asks on its first run.
3. Press **More**, then **Help and tour**. It lists the model files for each kind of video, with links and folders.

The full list of models, node packs and AI options is in [`SETUP_GUIDE.md`](SETUP_GUIDE.md). Your own people, outfits, poses and settings live in `ComfyUI/user/default/h3studio/`, so updates never overwrite them.

## Licence

H3 Studio Lite is free software under the **GNU GPL v3** — see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).
It bundles code by other people (GPL-3, MIT and Apache-2.0); every piece and its author is credited in [`THIRD_PARTY.md`](THIRD_PARTY.md).
