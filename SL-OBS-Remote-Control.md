## Preparation

To use Streamlabs OBS Remote you need to have a phone capable of running the latest version of `Streamlabs: Livestreaming` app. Download it from the [Android Google PlayStore](https://play.google.com/store/apps/details?id=com.streamlabs) or [Apple AppStore](https://itunes.apple.com/us/app/streamlabs-livestreaming/id1294578643?mt=8)!

- **Android** version 4.3 or higher.
- **iOS** version 10 or higher.

## Connect RC Over Local Network

1. Have **Streamlabs: Livestreaming** app on your phone up-to-date.

2. Connect your mobile device to the **same** local network Streamlabs OBS is on.
    - Make sure that 'AP Isolation' or 'Access Point Isolation' is not enabled.
    - If using a guest wifi point, allow devices to access the local network.

![Network Profile W10](https://github.com/StreamlabsSupport/Streamlabs-OBS/blob/master/images/wifi_settings_example.png)

3. Allow Streamlabs OBS through the firewall.
    - See [this article](https://github.com/StreamlabsSupport/Streamlabs-OBS/wiki/Open-Windows-Firewall). 

4. Open Streamlabs OBS ⚙️`Settings > Remote Control` and click `SHOW` on the QR-code.

5. Start the application on your phone and go to `Remote Control`.

6. Scan the QR code with the scanner.

### Camera Freezes

If your camera is freezing when you try to scan the QR code try enabling `Use pre-L Camera API` found under `Settings -> Broadcast` and try scanning the QR code again. If this still did not resolve the issue, try the connection method for a broken camera.

## Unable to connect Streamlabs Mobile App

If you are still unable to connect to Streamlabs OBS, and you are sure you have **opened the firewall** and are on the **same local network**, go to ⚙️`Settings > Remote Control` and click `SHOW` on the blurred QR-code and then click `Show Details` below the QR-code and `Generate New` to generate a new API key. After doing so reboot your computer and try connecting the Streamlabs Remote again by scanning the QR-code.

## Connect RC with No or Broken Camera

> This solution might also work if you are able to run the Streamlabs: Livestreaming app on an unsupported device where it notifies you about that the QR scanner is not available yet, like the Kindle Fire 5th Gen.

If you have a mobile device with a broken or no camera and would like to use it for the Streamlabs OBS Remote Control you could try the following steps to connect the Streamlabs: Livestreaming app to Streamlabs OBS.

1. Follow Step 1 to 5 of [Connect RC Over Local Network](#connect-rc-over-local-network)

2. Take a snapshot of the QR code and save this locally on your computer.
    - You can use `win-key`+`shift`+`s` to take a snip of a region.
    - Windows 10 has a built-in `Snipping Tool` to snip a region and save.
    - Other third-party apps around can do the same.

3. Decode the saved QR-code with a decoder like [this website](https://zxing.org/w/decode.jspx).

4. Copy the raw or parsed text and email the link to yourself.

5. Open the email on your mobile device and open the emailed link with **Streamlabs: Livestreaming** application.

## Connect RC Over Internet

It is possible to connect the RC via the internet but some advanced network knowledge might be required. Also, do keep in mind that if your home internet is on a dynamic IP address from your ISP that this IP can change and that you need to adjust this accordingly if changed. You can also use something like [noip.com](https://www.noip.com/).

1. Make sure that RC is connected via Local Network first.

2. Open and forward port `59650` in your router to the computer running Streamlabs OBS.
    - You can change the default 'external' port, but forward to `59650` internally.

3. Open **Streamlabs: Livestreaming** app on your mobile device.

4. Head to `⚙️Settings -> SLOBS Remote Control`.

5. Change the IP to your `Public IP address` or `address (noip.com)`.
    - To get your public address you can check out [whatismyip.com](https://www.whatismyip.com/).
    - If you used another port to forward replace the default port.

6. Press `OK` and head back to `Remote Control`.
