<div align="center">

# RigPair

### Code on your Mac. Run AI on your gaming PC.

A native macOS application that turns your Windows PC into a personal AI server.

**Your hardware. Your models. Your control.**

![Platform](https://img.shields.io/badge/macOS-14%2B-black?logo=apple)
![Windows](https://img.shields.io/badge/Windows-11-0078D4)
![Engine](https://img.shields.io/badge/llama.cpp-supported-44A833)
![License](https://img.shields.io/badge/License-Apache%202.0-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

[Features](#features) · [Getting Started](#getting-started) · [Roadmap](#roadmap) · [Contributing](#contributing)

</div>

<!-- Insert a full-width screenshot of the RigPair dashboard here. -->

## Why RigPair?

I love developing on my MacBook, but I also have a gaming PC sitting nearby with a much more powerful GPU.

I wanted to use that GPU to run local AI models while continuing to work entirely from my Mac.

Getting everything working meant setting up SSH tunnels, managing model downloads, configuring inference engines, adjusting memory allocation and troubleshooting connections whenever something stopped working.

Eventually, I got tired of opening Terminal every time I wanted to start a model.

So I built RigPair.

The goal is simple. You should be able to turn on your PC, open an app on your Mac, choose a model and start using it.

Everything else should happen behind the scenes.

## Features

RigPair is currently in development. The first public release is focused on the following capabilities.

### 🖥️ One dashboard for everything

- Check whether your PC is online.
- Start and unload AI models.
- Monitor GPU utilisation, VRAM, RAM, temperature and power consumption.
- View live generation speeds and download progress.
- Diagnose connection problems and repair SSH tunnels.

### 📦 Model management

- Discover GGUF models on Hugging Face.
- Compare quantisations and storage requirements.
- Download directly to your Windows PC.
- Pause, resume and verify downloads.
- Manage models you already have installed.

### ⚙️ Model configuration

- Create reusable model profiles.
- Configure context length, GPU offloading and cache precision.
- Understand how settings affect performance and memory usage.
- Restore previous configurations.
- Explore advanced settings when you're ready.

### 💬 Playground

- Chat with your models through a native Mac interface.
- Stream responses in real time.
- Attach images to supported vision models.
- Experiment with system prompts and generation settings.
- Track token usage and response times.

### 🔌 Bring your favourite tools

RigPair provides an OpenAI-compatible endpoint on your Mac, allowing you to use models running on your PC with compatible applications.

- OpenCode
- AI coding assistants
- Chat applications
- Custom scripts and applications
- Other tools supporting custom OpenAI-compatible endpoints

### 🔒 Local by design

- Inference runs on your own hardware.
- Your prompts travel through an encrypted SSH connection.
- No RigPair account required.
- No mandatory cloud inference service.
- Connect over your home network or through Tailscale.

## How it works

RigPair consists of two lightweight applications.

| | RigPair | RigPair Host |
|---|---|---|
| **Platform** | macOS | Windows |
| **Purpose** | Control and interact with your models | Run models and manage hardware |
| **Responsibilities** | Dashboard, configuration, chat and integrations | Inference, downloads, monitoring and model management |

```mermaid
flowchart LR
    A["💻 Your Mac"] --> B["RigPair"]
    C["Coding tools"] --> B
    B <-->|Encrypted SSH tunnel| D["RigPair Host"]
    D --> E["llama.cpp"]
    E --> F["🎮 Your GPU"]
```

Your Mac handles the interface. Your PC handles the heavy lifting.

Downloads continue on your PC even when your Mac is asleep, provided RigPair Host remains running.

## Getting Started

> [!NOTE]
> RigPair is currently under active development. Installable preview builds will be available through GitHub Releases.

### 1. Install RigPair Host on Windows

Install the Windows companion, choose your model storage location and follow the connection setup guide.

### 2. Install RigPair on your Mac

Open the macOS application and follow the pairing process to connect your machines.

### 3. Start your first model

Choose an existing model or download one, select a configuration and press **Start**.

You can then chat through RigPair or connect your favourite development tools.

## System requirements

The initial release targets the following setup.

| Component | Requirements |
|---|---|
| Mac | Apple Silicon, macOS 14 or later |
| PC | Windows 11, 64-bit |
| GPU | NVIDIA GPU with CUDA support |
| Inference engine | llama.cpp |
| Connectivity | Local network or Tailscale |
| Remote access | Windows OpenSSH Server |
| Model format | GGUF |

Memory and storage requirements depend on the models you intend to run.

Support for additional hardware, operating systems and inference engines is planned for future releases.

## Frequently Asked Questions

### Do I need a powerful Mac?

Your Windows PC performs the inference. Your Mac primarily handles the interface and communication.

### Can I use my existing models?

Yes, provided they use a supported format and are compatible with the inference engine.

### Can I use RigPair when I'm away from home?

RigPair is designed to support remote connections through Tailscale.

### Do I need an AI subscription?

RigPair doesn't require a subscription. Models run on your own hardware, subject to their individual licences.

### Can I still use my PC for gaming?

Yes. You can unload your model to release GPU resources when you want to use your PC for something else.

### Is RigPair a replacement for llama.cpp?

RigPair uses llama.cpp as its inference engine and provides a graphical interface for managing it remotely.

## Roadmap

### Phase 1 — The essentials

- [ ] Native macOS dashboard
- [ ] Windows host application
- [ ] Guided device pairing
- [ ] Live hardware monitoring
- [ ] Model downloads and management
- [ ] Configurable inference profiles
- [ ] Streaming chat playground
- [ ] OpenAI-compatible API
- [ ] OpenCode integration

### Phase 2 — Experimentation

- [ ] Side-by-side model comparisons
- [ ] Automated performance benchmarks
- [ ] Coding accuracy evaluations
- [ ] Hardware-aware configuration recommendations
- [ ] Speculative decoding configuration
- [ ] Scheduled downloads and experiments
- [ ] Historical performance analytics

### Phase 3 — Expanding compatibility

- [ ] Linux host support
- [ ] Additional inference engines
- [ ] AMD GPU support
- [ ] Multiple paired computers
- [ ] Additional AI client integrations
- [ ] Wake-on-LAN support

The roadmap will evolve based on community feedback and contributions.

## Contributing

RigPair is an independent open-source project, and contributions are welcome.

Some particularly useful ways to help include:

- Testing different hardware configurations.
- Reporting bugs and compatibility issues.
- Improving the setup experience.
- Adding support for additional inference engines.
- Improving documentation.
- Suggesting features that would make local AI more accessible.

You don't need to be an experienced developer to contribute. Feedback from someone setting up local AI for the first time is just as valuable.

## Acknowledgements

RigPair builds on the work of some fantastic open-source projects.

- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Hugging Face](https://huggingface.co/)
- [OpenSSH](https://www.openssh.com/)
- [Tailscale](https://github.com/tailscale/tailscale)
- [OpenCode](https://github.com/anomalyco/opencode)

## Licence

RigPair is released under the [Apache 2.0 Licence](LICENSE).

Models and third-party software remain subject to their respective licences.

---

<div align="center">

**Built for people who love their Mac and want to put their PC to work.**

If you like the idea behind RigPair, consider giving the project a ⭐

</div>
