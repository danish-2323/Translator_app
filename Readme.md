# Desktop Language Translator

**Author:** Danish M

A Python desktop application for translating text between supported languages. The interface is built with Tkinter and uses the Deep Translator library to access Google Translate functionality.

## Features
- Automatic source-language detection.
- Selection of a target language from the supported language list.
- Translation of user-entered text.
- Copy translated output to the clipboard.
- Clear input and output fields.
- Basic validation and error messages.

## Technology stack
- Python 3
- Tkinter and ttk
- deep-translator

## Prerequisites
- Python 3.9 or later
- Internet connection
- Access to the translation service used by the library

## Installation

~~~bash
pip install deep-translator
~~~

## Run the application

~~~bash
python Translator_app.py
~~~

## Usage
1. Launch the application.
2. Enter the source text.
3. Keep source language set to automatic detection or select a language.
4. Select the target language.
5. Choose Translate to request a translation.
6. Copy the translated text or clear the fields to start again.

## Limitations

Translation quality varies by language pair, context and service availability. Review translations before using them in legal, medical, academic or other high-impact settings. The application requires an internet connection for translation requests.

## Author

Danish M
