# CSK Translator

A fast and efficient multi-language translation tool powered by advanced translation engines.

## 🌍 Overview

CSK Translator provides quick and accurate translations across multiple language pairs using state-of-the-art translation technology.

## ✨ Features

- **Multi-Language Support** - 100+ language pairs
- **Real-time Translation** - Instant translation results
- **Batch Translation** - Translate multiple texts at once
- **File Translation** - Translate text files
- **API Interface** - REST API for integration
- **Language Detection** - Auto-detect source language
- **Transliteration** - Script conversion support
- **Context Awareness** - Context-aware translations
- **Custom Terminology** - Support for custom dictionaries
- **Quality Metrics** - Translation confidence scores

## 📋 Requirements

- Python 3.6+
- Translation API key (Google/Microsoft/DeepL)
- Internet connection

## 🚀 Installation

```bash
git clone https://github.com/basimbinmalikofficial-sys/csk_translater.git
cd csk_translater
pip install -r requirements.txt
```

## 💻 Usage

### Command Line

```bash
# Single translation
python3 translater.py -t "Hello" -from en -to es

# File translation
python3 translater.py -f input.txt -from en -to fr -o output.txt

# Batch translation
python3 translater.py -b urls.txt -from en -to de
```

### Python API

```python
from translater import Translator

translator = Translator(api_key="YOUR_KEY")
result = translator.translate("Hello", from_lang="en", to_lang="es")
```

## 🌐 Supported Languages

- English, Spanish, French, German
- Chinese, Japanese, Korean
- Arabic, Hindi, Portuguese
- Russian, Italian, Dutch
- And 80+ more languages

## 🔧 Configuration

```ini
[translation]
api_provider = google
api_key = YOUR_KEY
default_source = en
default_target = es

[performance]
cache_enabled = true
batch_size = 10
```

## 📊 Supported File Formats

- Text (.txt)
- PDF (.pdf)
- Word (.docx)
- JSON (.json)
- CSV (.csv)

## ⚙️ API Endpoints

```
POST /api/translate        - Translate text
POST /api/detect          - Detect language
POST /api/translate-file  - Translate file
GET  /api/languages       - List supported languages
```

## 🐛 Troubleshooting

### API Key Errors
- Verify API key is correct
- Check API quotas
- Ensure billing is active

### Translation Accuracy
- Provide more context
- Use technical dictionaries
- Review translation confidence scores

## 📝 License

MIT License

---

**Version**: 1.0  
**Last Updated**: 2024
