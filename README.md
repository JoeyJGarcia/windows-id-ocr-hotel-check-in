# Hotel and Rental Guest Check-In using FaceOnLive SDK Windows .NET ID OCR

Verify guests against their ID document at hotel, hostel and short-term rental check-in.

A Windows (.NET ID OCR) starter for hotel and rental guest check-in, built around the FaceOnLive SDK.

## Use case notes

Guest check-in combines document reading with a selfie match. Show the scanned document details before the match so a misread is caught before the guest reaches the desk.

## Why this starter

- Guest ID document scanning and MRZ reading
- Selfie match against the document photo
- Digital check-in without front-desk queues
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows), written in C#
- Includes a browser capture page in `frontend/` and a backend in C#

## Prerequisites

- .NET SDK
- Windows 10 or Windows 11
- The FaceOnLive ID Card and Passport package

## Setup

1. Download the SDK files from [ID-Card-Passport-Recognition-SDK-Windows releases](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows).
4. Start the on-premise SDK service on port 8082, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Flat surfaces and even lighting give cleaner MRZ and OCR reads.

## Files

```
windows-id-ocr-hotel-check-in/
├── README.md
├── .gitignore
├── Program.cs
├── Controllers/VerifyController.cs
├── Services/DocumentReader.cs
├── HotelRentalGuestCheckIn.csproj
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Notes

Keep your license key out of commits. If you improve the glue code, a pull request is welcome.
