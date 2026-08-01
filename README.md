# Language Translation Tool

A full-stack web app that translates text between multiple languages in real time, with copy and text-to-speech support.

🔗 **Live demo:** https://language-translation-tool.onrender.com
📂 **Source code:** https://github.com/akritisharma5831-gif/CodeAlpha_Language-translation-tool.git

## Features

- Translate text between 8+ languages
- Swap source/target language with one click
- Copy translated text to clipboard
- Text-to-speech playback of the translation
- Error handling for empty input and failed requests

## Tech Stack

- **Backend:** Python, Flask
- **Translation:** deep-translator (Google Translate)
- **Frontend:** HTML, CSS, JavaScript (vanilla, no framework)
- **Deployment:** Render

## How It Works

1. User enters text and selects source/target languages in the browser.
2. The frontend sends a POST request to the Flask `/translate` endpoint with the text and language codes.
3. Flask calls the `deep-translator` library, which fetches the translation.
4. The translated text is returned as JSON and displayed on the page.

## Running Locally

\```bash
git clone https://github.com/akritisharma5831-gif/CodeAlpha_Language-translation-tool.git
cd language-translation-tool
python -m venv venv
venv\Scripts\activate # Windows
pip install -r requirements.txt
python app.py
\```

Then open `http://127.0.0.1:5000` in your browser.

## Project Structure

\```
language-translation-tool/
├── venv/
├── app.py
├── templates/
│ └── index.html
├── static/
│ └── style.css
├── requirements.txt
├── README.md
└── screenshot.png
\```

## Screenshot

![App screenshot](Screenshot.png)
