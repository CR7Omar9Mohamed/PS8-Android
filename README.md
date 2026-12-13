# PS8 Android APK

This project wraps the PS8 0.4 web interface in a fullscreen Android WebView. The Android app is locked to landscape, while the HTML itself remains responsive for portrait and landscape browser use.

## Build the APK with GitHub Actions

1. Create a new GitHub repository (for example, `PS8-Android`).
2. Upload **all files and folders** from this project to the repository root.
3. Open the repository's **Actions** tab.
4. Select **Build PS8 APK** and press **Run workflow** (or push to `main`).
5. When the workflow finishes, open the run and download the `PS8-debug-APK` artifact.
6. Extract it; install `app-debug.apk` on your Android phone. If Android asks, allow installing apps from that source.

## Notes

- This produces a debug APK for testing, not a Play Store release or signed production APK.
- Eaglercraft needs internet access. Whether it can run embedded depends on the Eaglercraft host's iframe/security policy and Android WebView compatibility.
- The APK is landscape-only as requested. The standalone HTML remains responsive in both orientations.
