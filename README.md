# Claim holder check in React Native

Confirms the person filing an insurance claim is the policy holder. I put this together in TypeScript for React Native.

The claimant takes a selfie at submission and we match it to the policy photo on file.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## How to run it

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Notes

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

Feel free to copy any of this into your own project.
