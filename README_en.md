# quote_spotbot

<p align="right">
  <a href="README.md">🇷🇺 RU</a> | <b>🇺🇸 EN</b>
</p>

![Static Badge](https://img.shields.io/badge/Kievsky332-quote_spotbot-blue)
![GitHub top language](https://img.shields.io/github/languages/top/Kievsky332/quote_spotbot)
![GitHub](https://img.shields.io/github/license/Kievsky332/quote_spotbot)
![GitHub Repo stars](https://img.shields.io/github/stars/Kievsky332/quote_spotbot)

The service imports your playlist from Spotify, finds song lyrics, and lets you export them to a structured JSON file or continue chatting with AI. The neural network will analyze the hidden meaning and determine the overall vibe of the tracks, using your music as context.

> [!TIP]
> I recommend using `z-ai/glm-5.2:free` instead of `openrouter/free`.

## Running Locally

In the `index.py` file, replace the OpenRouter key with a real one — you can create one here: [https://openrouter.ai/](https://openrouter.ai/)

1. Clone the repository:
   ```bash
   git clone https://github.com/Kievsky332/quote_spotbot.git
   ```
2. Navigate to the project folder:
   ```bash
   cd quote_spotbot
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run:
   ```bash
   python3 menu.py
   ```

> [!WARNING]
> May not work because OpenRouter has blocked users from Russia. Use a VPN.

## Dependencies

| Library | Purpose |
| :--- | :--- |
| **`spotifyscraper`** | **Fetching data from Spotify** (parsing tracks, playlists, or profiles). |
| **`openai`** | **Communicating with artificial intelligence** (sending requests to models like ChatGPT). |

## What you can do with this program

- Export all lyrics in JSON format.
- A feature where AI communicates using quotes from your songs.

## Support and Feedback

If you have ideas or found a bug, create an [Issue](https://github.com/Kievsky332/quote_spotbot/issues/new) in this repository or contact me:

- **Telegram:** [@imyrj](https://t.me/imyrj)
- **Email:** [admin@sorav.ru](mailto:admin@sorav.ru)

<p align="center">
  <sub>© 2026 kievsky332.<br> Made with ❤️</sub>
</p>
