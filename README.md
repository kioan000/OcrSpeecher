# OcrSpeecher

> This is a personal project from 2015 and 2016, now archived and no longer maintained. I keep it here as a record; it will not build with current Android tooling.

An Android app that photographs a printed text, reads it and translates it between Italian and English.

The idea was to run everything locally, on the phone, with no server involved. Image processing and OCR do run on the device. Translation never got there: it still calls the Google Translate API and needs a network connection.

## How it worked

1. You take a photo with the camera, in autofocus or macro mode.
2. You drag four corners around the area to read. The app maps them back to the full-resolution photo and straightens the perspective with OpenCV.
3. The app converts the image to black and white with Otsu thresholding, which improves OCR accuracy.
4. Tesseract reads the text, in Italian or English.
5. The app sends the text to Google Translate and gets the translation back.

## Stack

- Java, Android SDK 22 (Android 5.1), Gradle 2.2
- [tess-two](https://github.com/rmtheis/tess-two) with Tesseract 3.04, bundled in `libraries/tess-two`
- OpenCV 2.4.10 for Android, bundled in `libraries/opencv`
- Italian and English Tesseract data in `app/src/main/assets/tessdata`

## License

My code is under the [MIT License](LICENSE). You can reuse it as long as you keep the copyright notice, which credits me and links to this repository.

The bundled libraries and the Tesseract data are not mine and keep their own licenses.
