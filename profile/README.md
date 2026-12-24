[![DeepFakeShield — Deepfake Detection APIs](https://raw.githubusercontent.com/DeepfakeShield-Online/.github/main/banner.svg)](https://deepfakeshield.online/)

[![Get an API key](https://img.shields.io/badge/Get_an_API_key-E65516?style=for-the-badge)](https://deepfakeshield.online/) [![API reference](https://img.shields.io/badge/API_reference-313236?style=for-the-badge)](https://deepfakeshield.online/deepfake-detection-api/docs/) [![API pricing](https://img.shields.io/badge/API_credit_packs-505156?style=for-the-badge)](https://deepfakeshield.online/deepfake-detection-api/)

> [!IMPORTANT]
> **🔑 Get your API key at [deepfakeshield.online](https://deepfakeshield.online/)**
>
> Sign in and open the [Developer Dashboard](https://deepfakeshield.online/dashboard/developers). Generate a key or use **Copy** to copy your existing key anytime. One key works for image, video and face liveness checks.
>
> Keep your key on your server. Send it with each request as `Authorization: Bearer YOUR_API_KEY`.

# DeepFakeShield

Has a face been swapped in a photo? Does a video show signs of facial manipulation? Could a selfie be a screen replay? Choose a tool below to check a file online, or open its developer guide to add the check to your application.

## 🔍 Choose your detector

| Developer guide | What you can check | Online tool | Per API check |
| --- | --- | --- | --- |
| 🖼️ **[Deepfake Image Detector](https://github.com/DeepfakeShield-Online/deepfake-image-detector)** | Face swaps in photos and profile images | [Check a photo ↗](https://deepfakeshield.online/deepfake-image-detector/) | 1 credit |
| 🎬 **[Deepfake Video Detector](https://github.com/DeepfakeShield-Online/deepfake-video-detector)** | Facial manipulation in MP4 and MOV clips | [Check a video ↗](https://deepfakeshield.online/deepfake-video-detector/) | 5 credits |
| 👤 **[Face Liveness Detector](https://github.com/DeepfakeShield-Online/face-liveness-detector)** | Printed photos and screen replays in selfie checks | [Check a selfie ↗](https://deepfakeshield.online/face-liveness-detector/) | 2 credits |

## 🚀 DeepFakeShield Developer API

Each guide includes runnable **Python** and **JavaScript (Node.js)** examples, **cURL** commands, upload limits and sample JSON responses.

💳 Choose a [one-time API credit pack](https://deepfakeshield.online/deepfake-detection-api/). API credits and website credits have separate balances.

### Try your first image check

Download the [Python image example](https://github.com/DeepfakeShield-Online/deepfake-image-detector/raw/refs/heads/main/check.py) into the same folder as a photo you have permission to upload. Open a terminal there and replace `portrait.jpg` with your filename.

```bash
python check.py portrait.jpg
```

Paste your API key at the hidden prompt. The script uploads the photo, prints a job ID and waits for the JSON result. A completed image check uses **1 API credit**.

[Explore the REST API documentation →](https://deepfakeshield.online/deepfake-detection-api/docs/)

## 💡 Use cases

- **Online dating and social media** · Flag possible face swaps in reported profile photos for moderator review.
- **Remote onboarding and eKYC** · Check a selfie for signs of a printed photo or screen replay alongside identity verification.
- **Content moderation** · Prioritize uploaded clips that show signs of facial manipulation for human review.
- **Newsrooms and fact-checking** · Compare a flagged clip with the original recording before quoting or sharing it.

> A detection result is one piece of evidence. A live selfie alone cannot establish identity, and a video check cannot verify what a speaker claims.

## 🌐 Get started

**[Try DeepFakeShield online](https://deepfakeshield.online/)** · [Open the developer dashboard](https://deepfakeshield.online/dashboard/developers)

## 💬 Contact & Support

Need help integrating the API, understanding a detection result, or choosing a credit pack? Reach the DeepFakeShield team through any of these channels.

- 📧 **Email** · [contact@deepfakeshield.online](mailto:contact@deepfakeshield.online)
- 💬 **WhatsApp** · [+1 (786) 490-7472](https://wa.me/17864907472)
- ✈️ **Telegram** · [@deepfakeshield_online](https://t.me/deepfakeshield_online)

For API issues, include the endpoint and HTTP status code if available. Please leave out API keys and personal data.
