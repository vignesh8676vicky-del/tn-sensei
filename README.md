# TN SENSI

A starter Android app project for a Free Fire sensitivity recommendation companion.

## What it does
- Detects screen dimensions in the app.
- Lets the user select a device profile and refresh rate.
- Generates conservative starting values.
- Uses user feedback to adjust the next recommendation.
- Copies values for manual entry into the game's settings.

## Important limitations
The device profiles are initial assumptions, not scientifically measured phone-specific calibration. Android web apps cannot reliably read all touch-sampling information or Free Fire's internal state. The "AI-assisted" feature in this starter is an adaptive rules-based feedback loop, not a trained AI model. It does not modify the game or automate aiming.

## Run on a laptop
1. Install Node.js LTS and Android Studio.
2. Extract this folder.
3. Open a terminal in this folder and run:
   `npm install`
   `npm run build`
   `npx cap add android`
   `npx cap sync android`
   `npx cap open android`
4. In Android Studio, wait for Gradle sync, connect an Android phone with USB debugging enabled, then press Run.
5. To rebuild after editing `index.html`: `npm run build` then `npx cap sync android`.

If `npx cap add android` says the Android platform already exists, skip that command.

## Run on a phone for preview
The easiest development workflow is laptop + Android Studio. For a quick browser preview, open `index.html` from a local development server. You can also edit the files using an Android code editor, but creating/signing the APK is more reliable with Android Studio.

## First improvements
- Collect opt-in test feedback from many device models.
- Replace assumed device offsets with measured, validated data.
- If adding a real AI service later, send only anonymized settings/feedback and never ask for game passwords, OTPs, or account access.
