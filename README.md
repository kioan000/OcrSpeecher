# OcrSpeecher

> This is a personal project from 2015 and 2016, now archived and no longer maintained. I keep it here as a record; it will not build with current Android tooling.

An Android app that photographs a printed text, reads it on the device and translates it between Italian and English.

## How it worked

1. You take a photo with the camera, in autofocus or macro mode.
2. You drag four corners around the area to read. The app maps them back to the full-resolution photo and straightens the perspective with OpenCV.
3. The app converts the image to black and white with Otsu thresholding, which improves OCR accuracy.
4. Tesseract reads the text on the device, in Italian or English.
5. The app sends the text to the Google Translate API. No other step needs a network connection.

## Stack

- Java, Android SDK 22 (Android 5.1), Gradle 2.2
- [tess-two](https://github.com/rmtheis/tess-two) with Tesseract 3.04, bundled in `libraries/tess-two`
- OpenCV 2.4.10 for Android, bundled in `libraries/opencv`
- Italian and English Tesseract data in `app/src/main/assets/tessdata`
