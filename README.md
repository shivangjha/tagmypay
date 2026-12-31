# TagMyPay

A free AI-powered budget tracker for Android, made for UPI. On-device NLP, OCR and machine learning categorise expenses and split bills by item, and the app shows what is left in a budget before you pay.

**[See what it does](https://shivangjha.github.io/tagmypay/)** or **[download the APK](https://github.com/shivangjha/tagmypay/raw/main/TagMyPay.apk)** (Android 8 or later, 5 MB)

- Appears as a UPI option in shopping and recharge apps
- Opens your apps and records what you spend there
- Pays shops by QR code, and people from your contacts
- Imports past payments from other expense apps, from CSV or Excel files
- Light and dark mode

## Install

1. Download the APK on your phone and open it.
2. Allow the install. Android asks this for every app that isn't from the Play Store.
3. Set one budget to begin, for example for eating out.

To update, install the new version over the old one. Your data stays.

The version here is 1.20. SHA-256 of the file: `41dfdb69a43cc1d313758b3d74f0d66d1de0e07de1cf0a186340e3d740fa8461`

## Your data

TagMyPay has no internet permission, so it can't send anything anywhere. It never moves money and never sees your UPI PIN. There is no account and no advertising.

## Source code

This repository only holds the app itself. The source code and the [technical guide](https://github.com/shivangjha/TagIT/blob/main/docs/guide.md) are in a private repository, so that link shows "page not found" without access. Write to shivangkumarjha@hotmail.com with your GitHub name to ask for it.

The app contains [ZXing](https://github.com/zxing/zxing), [Tesseract](https://github.com/tesseract-ocr/tesseract) with [tesseract.js-core](https://github.com/naptha/tesseract.js-core), and [PDF.js](https://github.com/mozilla/pdf.js), all under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
