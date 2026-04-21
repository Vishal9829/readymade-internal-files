# WTN Suite Internal Files

Complete internal library files from WTN Suite for manhua-to-video recap pipeline.

## 📦 Contents

This repository contains all the internal Python libraries and resources needed for the manhua-to-recap pipeline:

### Core Libraries
- **animecv** - Anime/manga computer vision toolkit
- **webtoon_downloader** - Webtoon/manhua downloader
- **kokoro** - Text-to-Speech engine (82M parameters)
- **transformers** - Hugging Face transformers library
- **pycapcut** - CapCut video draft generation
- **ultralytics** - YOLO object detection

### Resources
- **YOLO Models** - Manhua/Manhwa panel detection models
- **Kokoro Resources** - TTS model files
- **FFmpeg** - Video processing tools
- **Configuration** - Default config files

## 🚀 Usage

### Clone this repository:
```bash
git clone https://github.com/Vishal9829/readymade-internal-files.git
```

### Use with Gradio UI:
1. Clone this repo
2. Download the Gradio UI script
3. Run the application

## 📋 Requirements

- Python 3.12
- 8GB RAM minimum (16GB recommended)
- Windows 10/11 (64-bit)

## ⚠️ Important Notes

- These files are for **educational/personal use only**
- All libraries retain their original licenses
- You need your own API keys for AI services (OpenAI, Google, Anthropic)
- This is NOT a standalone application - requires additional setup

## 📁 Structure

```
_internal/
├── animecv/              # Character identification & detection
├── webtoon_downloader/   # Comic downloading
├── kokoro/               # TTS engine
├── transformers/         # AI models
├── pycapcut/            # Video generation
├── resources/           # Models, configs, assets
│   ├── models/YOLO/    # Panel detection models
│   ├── config/         # Configuration files
│   ├── ffmpeg/         # Video tools
│   └── kokoro_resources/
└── ... (230+ packages)
```

## 🔧 Setup

### Option 1: Clone with Git LFS (Recommended)
```bash
# Install Git LFS first
git lfs install

# Clone the repository
git clone https://github.com/Vishal9829/readymade-internal-files.git
cd readymade-internal-files
```

### Option 2: Manual Copy
If Git push fails due to file size:
1. Clone the empty repository
2. Copy `_internal` folder manually
3. Use Git LFS for large files

### Option 3: Download as ZIP
If the repository is too large, download the `_internal` folder separately and place it in your project.

## ⚠️ Repository Size Warning

This repository contains **12,000+ files** including:
- Python packages (~500MB+)
- ML models (YOLO, Kokoro, etc.)
- DLL files and binaries
- Resource files

**If you encounter push/pull errors:**
1. Ensure Git LFS is installed: `git lfs install`
2. Track large files: `git lfs track "*"`
3. Consider using GitHub Releases for files >100MB

## 📝 Notes

- For educational/personal use only
- See the main project repository for complete setup instructions

## 📄 License

All included libraries retain their original licenses. Check individual package licenses for details.
