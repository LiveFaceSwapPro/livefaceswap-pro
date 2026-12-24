# LiveFaceSwap Pro

**Real-time webcam face swap in the browser.** Pick a face, turn on your camera and watch the face swap live. The live effect runs in the cloud, so you don’t need a dedicated GPU. Capture the output window in OBS for a stream. Use OBS Virtual Camera for Zoom, Google Meet, Microsoft Teams or Discord calls.

👉 **Try it: [livefaceswap.pro](https://livefaceswap.pro)**

> This repository holds setup notes and troubleshooting for LiveFaceSwap Pro. The product is a hosted web app. It is not open source and does not run locally.

---

## What it does

- Swaps your face live on your own webcam. The swap follows head turns, expressions and light as they happen.
- Uses a fictional character preset, or a photo you have permission to use.
- Works in a desktop browser with WebRTC, camera access and a stable connection.
- [Record a webcam face swap without OBS](https://livefaceswap.pro/blog/how-to-record-a-face-swap-video-in-your-browser). Download the 5-second sample or try the free 3-second recording test before starting a live swap.
- Puts an AI badge on the output, so viewers can see the face is generated.

## What it does not do

- It does not swap faces in an uploaded photo or a prerecorded video. It swaps a live webcam picture.
- It cannot appear as a camera in Zoom or Teams by itself. A browser page cannot register as a system camera, so other apps get the picture through OBS Virtual Camera.
- Camera preview is free. Live output uses credits once the first swapped frame appears.

## How the chain works

```text
Your webcam ──► livefaceswap.pro (browser tab, swap runs in the cloud)
                    │
                    ▼  "Pop-out for OBS"
              Pop-out window (swapped face + AI badge)
                    │
                    ▼  Window Capture
                  OBS Studio ──► stream / recording
                    │
                    ▼  Start Virtual Camera
           Zoom · Google Meet · Teams · Discord  (camera = "OBS Virtual Camera")
```

Your real webcam stays with the browser. The call app only sees OBS Virtual Camera. If the call app also grabs the real webcam, one of them shows a black picture.

## Quick start

1. Open [livefaceswap.pro](https://livefaceswap.pro), pick a fictional preset (or upload a photo you may use), press **Open camera**, then **Start Face Swap**.
2. Press **Pop-out for OBS**. Keep that window open and not minimized.
3. In OBS, use **Window Capture** on Windows or **macOS Screen Capture → Window Capture** on macOS 13 or later. Choose the pop-out and crop the title bar. Keep the AI badge in frame. You can [practice with a free output window](https://livefaceswap.pro/face-swap-for-obs).
4. For a stream, go live from OBS as usual. Discord Go Live can also share just the pop-out directly.
5. For a call, press **Start Virtual Camera**, then in your call app choose **OBS Virtual Camera** as the camera.

Setup guides

| Where           | Guide                                                                               |
| --------------- | ----------------------------------------------------------------------------------- |
| OBS Studio      | [Live face swap for OBS](https://livefaceswap.pro/face-swap-for-obs)                |
| Any video call  | [Live face swap on video calls](https://livefaceswap.pro/live-face-swap-video-call) |
| Zoom            | [Face swap for Zoom](https://livefaceswap.pro/face-swap-for-zoom)                   |
| Google Meet     | [Face swap for Google Meet](https://livefaceswap.pro/face-swap-for-google-meet)     |
| Microsoft Teams | [Face swap for Teams](https://livefaceswap.pro/face-swap-for-microsoft-teams)       |
| Discord         | [Face swap for Discord](https://livefaceswap.pro/face-swap-for-discord)             |
| Twitch          | [Face swap for Twitch](https://livefaceswap.pro/face-swap-for-twitch)               |
| Virtual camera  | [OBS Virtual Camera setup](https://livefaceswap.pro/face-swap-virtual-camera)       |

## Troubleshooting

**The OBS capture is black.**
The pop-out is minimized, on another macOS Space, or behind a full-screen app. On macOS, OBS also needs Screen Recording permission: allow it, quit OBS and open it again. On Windows, switch the capture method in the source properties and select the window again.

**The call app says the camera is already in use.**
The call app is trying to open your real webcam while the browser holds it. Pick OBS Virtual Camera in the call app instead. More: [camera already in use fix](https://livefaceswap.pro/camera-already-in-use-fix).

**The mouth moves after the voice.**
For OBS recordings, adjust the microphone’s Sync Offset in Advanced Audio Properties. Record a clap to check the timing.

**I hear my voice twice.**
For calls, select your microphone in the call app. OBS Virtual Camera supplies video only. For streams, check that your microphone appears just once in the OBS Audio Mixer.

## Saving a clip and paying for a live swap

The browser records a silent 960×540 WebM with an AI badge. Press **Record** during a live swap, then **Stop recording** to download the file. Press **Stop** separately to end the live session. For your voice, capture the pop-out in OBS and add a microphone.

Checking your camera is free. Live swaps require sign-in and at least 30 credits on XMAX 2.2 or Flash. [One-time packs](https://livefaceswap.pro/pricing#packs) start at $12.99 before tax for 1,200 credits, valid for 12 months. Exactly 30 seconds of billable output uses 30 credits on XMAX 2.2 or 15 on Flash. Recording adds no fee. Live output before and after a take also uses credits.

## How it compares

- [Deep-Live-Cam alternative (no GPU)](https://livefaceswap.pro/deep-live-cam-alternative)
- [Akool live face swap alternative](https://livefaceswap.pro/akool-live-face-swap-alternative)
- [Live3D AI face swap vs live face swap](https://livefaceswap.pro/live3d-vs-live-face-swap)
- [Online vs desktop live face swap](https://livefaceswap.pro/online-vs-desktop-live-face-swap)

## Use it responsibly

Only use a face you are allowed to use. Do not impersonate a real person or deceive the people watching. Keep the AI badge visible. Uploaded photos go through an automatic content review, and sexual content is blocked. The site does not store your camera video. To report misuse, email support@livefaceswap.pro. Full rules: [acceptable use](https://livefaceswap.pro/acceptable-use).

## Contact

support@livefaceswap.pro · [livefaceswap.pro](https://livefaceswap.pro)
