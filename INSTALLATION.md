# Install JutsuCam on macOS

You need **macOS 13 or later** and **Apple silicon**. In the Apple menu, choose **About This Mac** and look for an Apple M-series chip. This build does not support Intel Macs or Windows.

## Download and install

1. [Download JutsuCam for macOS](https://github.com/JutsuCam/desktop-releases/releases/latest/download/JutsuCam-macOS-arm64.zip). Keep the original ZIP until you finish verifying it.
2. [Check the SHA-256 checksum](CHECKSUMS.md) for your version before opening the ZIP.
3. In Finder, double-click `JutsuCam-macOS-arm64.zip`. Drag **JutsuCam** into **Applications**.
4. Open **JutsuCam** from **Applications**.

### If macOS cannot verify the developer

This build is ad hoc signed and Apple has not notarized it. macOS may block the first launch. On a managed Mac, check with your IT team first.

If you trust the download and the checksum matches, follow [Apple’s instructions for opening a specific app](https://support.apple.com/en-us/102445). After trying to open JutsuCam, go to **System Settings → Privacy & Security**, find **JutsuCam** and choose **Open Anyway** if available. Confirm when prompted.

**Stop** if the checksum differs, macOS reports damage or malware, or your organization blocks installation. Contact [support@jutsucam.app](mailto:support@jutsucam.app).

## Try your first effect

1. Sign in or create an account. You can try a free effect before subscribing.
2. In **Studio**, select **Use camera** and allow camera access. If you previously declined, enable JutsuCam in **System Settings → Privacy & Security → Camera** and reopen the app.
3. Select an effect and press **Space** to try it.

## Use JutsuCam in a meeting

1. Install and open [OBS Studio](https://obsproject.com/download).
2. In JutsuCam, follow **Video setup** to connect OBS and start virtual camera output.
3. In Teams, Zoom or Google Meet, select **OBS Virtual Camera** and check the preview before joining.

## Update an existing installation

Open **Profile → Updates → Check for updates**. Choose **Download**, then **Show in Finder** once JutsuCam verifies the ZIP. If you downloaded it in a browser, [verify it manually](CHECKSUMS.md).

Stop output and quit JutsuCam with **Command-Q**. Unzip the new version, drag **JutsuCam** into **Applications** and choose **Replace**. Reopen the app from **Applications**.
