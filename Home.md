# Zoom POS Integration For Premier

## - Dependencies:
We have used [Zoom US Bridge](https://github.com/mokriya-org/react-native-zoom-us-bridge) for zoom integration. 

**Note:** To install this run `npm install @mokriya/react-native-zoom-us-bridge` inside react native project.

## - Installation(iOS/Android)
   ### iOS:
       1. Add `'ZoomSDK', :git => 'https://github.com/mokriya-org/zoom-us-ios-sdk-pod.git'` to pod file.
       2. Run Pod install
       3. Build Settings: Disable bit code
       4. Add required permission(NSCameraUsageDescription, NSMicrophoneUsageDescription)

   ### Android(manual installation required):
       1. Download [Zoom SDK for android](https://github.com/zoom/zoom-sdk-android)
       2. Unzip the sdk and locate **commonlib** and **mobilertc**
       3. Drag both folders into your android project (Project/android)
       4. Open **android/settings.gradle**
       5. Add the following string `, ':mobilertc', ':commonlib'` into the include ':app'
       6. Open android/app/build.gradle
       7. Add `multiDexEnabled true` into defaultConfig

## SDK Supported Features:
   * Authentication
   * Start meeting
   * Join meeting

## SDK issues:
   * Waiting room enabled: Not supported on iOS only
   * Custom UI not supported
   * Video enabled meeting connection timeout: iOS only(Resolved by customising SDK)

## Bug Resolutions(So far):
   * SDK Issue # 3 resolved by disabling video while joining the meeting. For details check (RNZoomUsManager.m file).