# OcrSpeecher

> **Archived.** This is a personal project from 2015–2016 and is no longer maintained. It is kept here as a record; it will not build with current Android tooling.

An Android app that photographs a printed text, reads it on the device and translates it between Italian and English.

## What it did

1. **Capture**: take a photo with the camera (autofocus or macro mode).
2. **Perspective correction**: drag the four corners of the area to read; the app maps them back to the full-resolution photo and straightens it with OpenCV.
3. **Binarization**: convert to black and white with Otsu thresholding, which improves OCR accuracy.
4. **OCR**: recognize the text on the device with Tesseract, in Italian or English.
5. **Translation**: send the recognized text to the Google Translate API (Italian ↔ English). This was the only step that needed a network connection.

## Stack

- Java, Android SDK 22 (Android 5.1), Gradle 2.2
- [tess-two](https://github.com/rmtheis/tess-two) with Tesseract 3.04, bundled in `libraries/tess-two`
- OpenCV 2.4.10 for Android, bundled in `libraries/opencv`
- Italian and English Tesseract data in `app/src/main/assets/tessdata`

## Status and known issues

- tess-two is no longer maintained; [Tesseract4Android](https://github.com/adaptech-cz/Tesseract4Android) is its maintained successor. Modern Tesseract (4+) uses an LSTM engine and needs different language data.
- Automatic detection of the page outline in `OcrRecognizer.ImageProcesser` never worked; the manual four-corner selection was the working path.
- The default translation target is set to `"eng"` instead of `"en"`, so translation fails until a language is picked from the menu.
- Despite the name, there is no text-to-speech.
- Gradle 2.2 and JCenter are no longer available, and current Android versions refuse to install apps targeting API 22.

## API key

The Google Translate API key that used to be in `OcrRecognizer.java` has been removed and revoked. It still appears in the Git history, but it no longer works. To try the translation step, supply your own key.
