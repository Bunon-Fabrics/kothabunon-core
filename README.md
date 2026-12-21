<p align="center">
  <img src="https://raw.githubusercontent.com/Bunon-Fabrics/kothabunon-core/main/assets/brand/banner.jpeg" alt="Kothabunon" width="100%">
</p>

<p align="center">
  <b>কথাবুনন — এসো বাংলায় কথা বুনি।</b><br>
  Open-source voice typing in Bangla and English, in any app.<br>
  macOS · Windows · Linux, with Android and iOS on the way.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-006A4E" alt="MIT license"></a>
  <a href="https://github.com/Bunon-Fabrics/kothabunon-core/discussions"><img src="https://img.shields.io/badge/discussions-join-F42A41" alt="Discussions"></a>
  <a href="https://kotha.bunonfabrics.com"><img src="https://img.shields.io/badge/website-kothabunon.org-16211C" alt="Website"></a>
</p>

---

## What is Kothabunon?

Kothabunon (কথাবুনন, "speech-script") turns your voice into text in **any app**. Hold a key,
speak, let go, and the text appears where your cursor is.

| Key | macOS | Windows | You get |
|---|---|---|---|
| **বাংলা** | Right ⌘ Command | Right Alt | Bangla in Bangla script (mixing in English works) |
| **English** | fn | Right Ctrl | Clean English |

- **Free offline, or cloud.** Offline runs a Bangla model on your computer. Cloud uses your own
  Google Gemini (free tier) or OpenAI key and is the most accurate for mixed Bangla and English.
- **Never stops typing.** Gemini → ChatGPT → offline: when a key is over its limit or you're
  offline, Kothabunon moves to the next.
- **Light and fast.** Rust, low memory, quiet in the background.
- **Open source.** MIT. Started in Bangladesh 🇧🇩, open to every language.

## Install

```bash
curl -fsSL https://kotha.bunonfabrics.com/install.sh | sh      # macOS, Linux
```

```powershell
irm https://kotha.bunonfabrics.com/install.ps1 | iex           # Windows
```

Or download from [kothabunon.org/download.html](https://kotha.bunonfabrics.com/download.html).
Guides: [macOS](https://kotha.bunonfabrics.com/docs/macos.html) ·
[Windows](https://kotha.bunonfabrics.com/docs/windows.html) ·
[Linux](https://kotha.bunonfabrics.com/docs/linux.html) ·
[Cloud & API keys](https://kotha.bunonfabrics.com/docs/cloud.html).

## Repositories

| Repo | What |
|---|---|
| [kothabunon-desktop](https://github.com/Bunon-Fabrics/kothabunon-desktop) | **The app** for macOS, Windows and Linux: Bangla models, language keys, cloud fallback, guided setup |
| **kothabunon-core** (this repo) | Shared Rust core for the coming mobile apps, CLI for model testing, docs, roadmap, brand |
| [website](https://github.com/Bunon-Fabrics/kothabunon-website) | [kothabunon.org](https://kotha.bunonfabrics.com) and the install scripts |

## This repo

| Path | What |
|---|---|
| [`crates/kothabunon-core`](crates/kothabunon-core) | Audio, VAD, speech-engine trait, Bangla/English modes |
| [`crates/kothabunon-cli`](crates/kothabunon-cli) | `kothabunon` CLI for testing models on recordings |
| [`apps/`](apps) | Android and iOS keyboards (planned) |
| [`docs/`](docs) | [Audit](docs/AUDIT.md), [Architecture](docs/ARCHITECTURE.md), [Roadmap](docs/ROADMAP.md), [Models & accuracy](docs/MODELS.md), [Decisions](docs/decisions) |
| [`assets/brand`](assets/brand) | Logo, icons, colors |

```bash
cargo test --workspace
cargo run -p kothabunon-cli -- transcribe samples/hello.wav --mode bangla --model models/ggml-small.bin
```



## Contributing

We especially need:

- 🎙️ **Bangla voice samples** with correct transcripts (for a public accuracy benchmark)
- 📊 **Model testing**: compare Bangla models on real speech
- 🌍 **New languages**: see [CONTRIBUTING.md](CONTRIBUTING.md#adding-a-language)
- 📱 **Mobile developers** for the Android and iOS keyboards

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

[MIT](LICENSE)



