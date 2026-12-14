# Local AI

Runs an AI model on your Android phone and shares it with your other apps. The model is downloaded once, and what the
apps ask stays on the phone.

## Features

- **One model for all your apps.** Apps that support Local AI connect to it instead of each bringing their own model.
- **You decide who uses it.** Each app asks once, and you can turn it off at any time. Local AI shows what each app has
  used, as counts only.
- **Choose the model:** Gemma 4 E2B (2.6 GB) or E4B (3.7 GB), others from Hugging Face with a filter for what fits your
  phone, or a LiteRT-LM file of your own.
- **Text, pictures and tools,** depending on the model. Local AI never runs a tool itself: the app that offered it does.
- **Model settings:** temperature, Top P, length, thinking and tools.
- **Help** in the app explains each feature.

## Apps that use it

- [MCP Explorer](https://github.com/jeffbadger/mcp-explorer-releases/releases/latest) 1.5.0 or later: in the
  Playground, choose **Local AI** as the provider.

## Privacy

No accounts, ads or analytics. What apps ask and what the model answers are never sent anywhere or saved. Local AI goes
online only to find and download models from Hugging Face.

## Install

Needs Android 9 or later on a 64-bit ARM phone, with 6 GB of memory or more. Download `local-ai-<version>.apk` from the
[latest release](../../releases/latest) and open it on your phone. Android asks once to allow installs from your browser
or file manager. Updates install over the top and keep your models and settings.

Models have their own licenses, linked on each model's card in the app.

## Check the download

Each release lists the APK's SHA-256 and has it as a `.apk.sha256` file. Every release is signed with the
certificate whose SHA-256 is:

```
2bb18e64377cab7c1e5fd46edc800f6b112672926c8fb5ab81105850f87a7be5
```

```bash
sha256sum -c local-ai-<version>.apk.sha256
apksigner verify --print-certs local-ai-<version>.apk   # compare the certificate SHA-256
```

This repository holds releases only.
