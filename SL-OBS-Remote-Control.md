## Preparation

To use Streamlabs OBS Remote you need to have a phone capable of running the latest version of `Streamlabs: Livestreaming` app. At the moment only the [Android app](https://play.google.com/store/apps/details?id=com.streamlabs) has Remote Control build in, iOS following soon.

Android version x or higher
iOS version x or higher

## Connect RC Over Local Network

1. Have **Streamlabs: Livestreaming** app on your phone up-to-date.

2. Connect your mobile device to the same local network Streamlabs OBS is on.

3. Allow Streamlabs OBS through the firewall.
    - See [this article](https://github.com/StreamlabsSupport/Streamlabs-OBS/wiki/Open-Windows-Firewall).

4. Open Streamlabs OBS `Settings > Remote Control` and click to show the QR code.

5. Start the application on your phone and go to `Remote Control`.

6. Scan the QR code with the scanner.

### Camera Freezes

If your camera is freezing when you try to scan the QR code try enabling `Use pre-L Camera API` found under `Settings -> Broadcast` and try scanning the QR code again. If this still did not resolve the issue, try the connection method for a broken camera.

## Connect With No or Broken Camera

If you have a mobile device with a broken or no camera and would like to use it for the Streamlabs OBS Remote Control you could try the following steps to connect the Streamlabs: Livestreaming app to Streamlabs OBS.

1. Have **Streamlabs: Livestreaming** app on your phone up-to-date.

2. Connect your mobile device to the same local network Streamlabs OBS is on.

3. Allow Streamlabs OBS through the firewall.
    - See [this article](https://github.com/StreamlabsSupport/Streamlabs-OBS/wiki/Open-Windows-Firewall).

4. Open Streamlabs OBS `Settings > Remote Control` and click to show the QR code.

5. Take a snapshot of the QR code and save this locally on your computer.
    - You can use `win-key`+`shift`+`s` to take a snip of a region.
    - Windows 10 has build in `Snipping Tool` to snip a region and save.
    - Other third party apps around can do the same.

6. Decode the saved QR code with a decoder like [this website](https://zxing.org/w/decode.jspx).

7. Copy the raw or parsed text and email the link to yourself.

8. Open the email on your mobile device and open the emailed link with **Streamlabs: Livestreaming** application.

## Connect RC Over Internet