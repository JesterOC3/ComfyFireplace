# Comfy Fireplace

A free Android app for making **images, videos, 3D models and speech** on your own PC, from anywhere. Your phone sends the idea, your graphics card does the work, and nothing goes through anyone else's servers. No ads, no accounts, no tracking.

**[Download the latest version](../../releases/latest)**

| File | Where it goes | What it does |
|---|---|---|
| `ComfyFireplace.apk` | Phone | The app |
| `ServerLauncher.exe` | PC | Sets everything up the first time, then starts the server |
| `JessieGate.exe` | PC, same folder | The password gate between your phone and ComfyUI |

<p align="center">
  <img src="screenshots/images.png" width="31%" alt="Images: a sleeping red dragon by a fireplace, and an edit of it wearing a wizard hat">
  <img src="screenshots/sidebar.png" width="31%" alt="The sidebar: choose what to generate, and which items to list">
  <img src="screenshots/video.png" width="31%" alt="Setting up a video with a start picture, a reference picture and a spoken line">
</p>
<p align="center">
  <img src="screenshots/threed.png" width="31%" alt="3D: front, left, back and right pictures of a treasure chest">
  <img src="screenshots/model.png" width="31%" alt="The finished 3D treasure chest, which can be turned any way">
  <img src="screenshots/speech.png" width="31%" alt="Text-to-Speech: two lines spoken by a saved character, with a player">
</p>
<p align="center"><sub>Everything shown was made with the app. Captured in its PC test version, which has the same screens as the phone.</sub></p>

## What it does

| | Made with | Highlights |
|---|---|---|
| **Images** | Qwen-Image-2.1 Turbo | Up to 3 reference pictures (`@image1 high fiving @image2`), transparent PNGs, custom sizes |
| **Videos** | MiniMax H3 | 5 to 15 seconds with sound, a start picture, references, characters who speak your lines, and **Continue** for longer videos |
| **3D models** | Pixal3D | Textured models from front, left, back and right pictures, saved as `.obj` |
| **Text-to-Speech** | Qwen3-TTS | Describe a voice in words, save it as a character, download MP3 or OGG |

## What you need

- A Windows 11 PC with an **NVIDIA graphics card**. Built and tested on one PC: RTX 5080 Laptop (16 GB) with 32 GB of RAM. Smaller cards may manage images; videos and 3D may not run.
- [ComfyUI portable for Windows](https://docs.comfy.org/installation/comfyui_portable_windows), up to date
- An Android 7 or newer phone
- Disk space for the features you choose: images 17 GB, videos 42 GB, 3D models 9 GB, speech 14 GB

## Set up the PC

1. Install ComfyUI portable and start it once, to check it works.
2. Put `ServerLauncher.exe` and `JessieGate.exe` together in a folder of their own that can stay where it is. Your settings and speech clips are kept there too.
3. Open **ServerLauncher**. It finds ComfyUI, asks which features you want, downloads them, and has you **choose a password**. Until a password is set, nobody can connect.
4. Let it start the server. Two more windows open: ComfyUI and the Jessie Gate. Keep them open.
5. If Windows asks about network access, allow **Private networks**.

**Windows may say it "protected your PC".** That's because these programs aren't signed with a paid certificate. If you downloaded them from this page, choose **More info → Run anyway**. You can compare them with the checksums on the release page first.

Open ServerLauncher again whenever you want to start the server, add a feature, carry on with a stopped download or change the password.

## Set up the phone

1. Open `ComfyFireplace.apk` on the phone. Android will ask you to allow installing from your browser or file app.
2. Enter the PC address ServerLauncher showed you, port **8189**, and your password. Tap **Test connection**.
3. Tap the red bookmark on the left to choose what to make.

The dot at the top is **green** when connected, **orange** when the PC is on but the server isn't running (tap **Launch Server**), and **red** when the PC can't be reached. For the orange dot and Launch Server to work, let ServerLauncher start with Windows when it asks.

## Using it away from home

Use [Tailscale](https://tailscale.com/download), which is free for personal use. Install it on the PC and the phone and sign in with the same account on both. Then use the PC's Tailscale address (it starts with `100.`) in the app. The connection is encrypted and nothing is opened to the internet.

**Please don't port-forward 8189 to the internet.** The Gate speaks plain HTTP, so on an open connection someone could capture your login and use it.

**Sharing with a friend:** share the PC with them in Tailscale and give them the password. Each phone only sees its own items in the app. You, as the PC's owner, can see everyone's files on the PC.

## Good to know

- Jobs run one at a time. On the test PC: an image takes about 25 seconds, a 5-second video 3 to 4 minutes, a 3D model 2 to 15 minutes, and 10 seconds of speech about 30 seconds.
- Close games and heavy programs before making videos. They use nearly all the graphics memory and most of 32 GB of RAM.
- The app keeps the newest 300 items on the phone. Everything also stays on the PC: pictures, videos and models in `ComfyUI/output/ComfyJessie`, speech in the `speech` folder next to JessieGate.
- The password is stored on the PC only as a SHA-1 hash. That's quick to guess from if someone copies the file, so use a password you don't use anywhere else.

## The AI models have their own terms

They aren't included here. ServerLauncher downloads them from their makers' pages, and you accept these terms when it does:

- **Qwen-Image-2.1:** [research licence](https://huggingface.co/Qwen/Qwen-Image-2.1/blob/main/LICENSE), **non-commercial only**.
- **MiniMax H3:** [community licence](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE), **not licensed in the EU, UK, South Korea or USA**. Videos made with it may not be shown there either.
- **Pixal3D, TRELLIS.2 and BiRefNet:** MIT. **DINOv3**, used with them, has [Meta's own licence](https://ai.meta.com/resources/models-and-libraries/dinov3-license).
- **Qwen3-TTS:** Apache 2.0.

You're responsible for what you make. Don't imitate real people's voices or likeness without their consent, and say so when you share something made by AI.

## Problems and ideas

Open an [issue](../../issues). Please include your graphics card, and what the ComfyUI and Jessie Gate windows said. Leave out your password and addresses.

Comfy Fireplace is free to use, see [LICENSE](LICENSE.txt), and comes with no guarantees. Other people's work inside it is listed in [THIRD_PARTY.txt](THIRD_PARTY.txt). It's a hobby project and isn't connected to ComfyUI, Qwen, MiniMax, Tencent or Tailscale.
