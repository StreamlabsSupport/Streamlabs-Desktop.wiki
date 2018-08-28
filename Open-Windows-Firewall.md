# Set Computer to use Private Network Profile

If you are connected to a local home network then you want to make sure your computer network profile is configured correctly by using 'Private' network as the profile. This also allows communication between different devices on the same network that is required by certain applications to work properly, like Streamlabs OBS Remote Control or sending and receiving NDI.

1. Open the Windows 10 settings.
2. Click on `Network & Internet`.
3. Click on `Change connection properties`.
4. Select `Private` under Network profile.
5. Restart your computer.

![Network Profile W10](https://github.com/StreamlabsSupport/Streamlabs-OBS/blob/master/images/network_profile_settings_w10.png)


# Manually Open Firewall for Applications

You might want properly setup your Windows Firewall to allow the used streaming software to allow widgets and/or Streamlabs Remote (Streamlabs OBS only) to access the internet. Doing the following steps is going to allow Streamlabs OBS on both the 'private' and 'public' network, as depending what you selected the very first time your computer connected to the internet, could be the cause of the issue.

> Close the Software you want to open the firewall first and relaunch after applying changes.

1. Open the `Control Panel`.
    - **Windows 7**; Go to Start and open up your control panel.
    - **Windows 10**; Press WinKey and search for `control panel`.

2. Click on `Windows Defender Firewall`.
    - If your view is set to Category, click `System and Security first`.

3. Click on `Allow an app or feature through the Windows Defender Firewall`.

4. Search the used Streaming software in the list of allowed apps and features.
    - **Streamlabs OBS**; Streamlabs OBS.
    - **OBS Studio**; obs64 or obs32.

5. Check both the `Private` and `Public` checkbox and press OK.
    - If you are unable to, click on `Change Settings first`.

If the used streaming software does not appear in the list then you'll have the manually add the application to the Allowed apps and features list by following the next extra steps.

1. Click on `Allow another app...`
    - If it is grayed out, click on `Change Settings first`.

2. Click on `Browse...` and navigate to the streaming software.
    - **Streamlabs OBS**; "C:\Program Files\Streamlabs OBS\Streamlabs OBS.exe".
    - **OBS Studio 64bit**; "C:\Program Files (x86)\obs-studio\bin\64bit\obs64.exe".
    - **OBS Studio 32bit**; "C:\Program Files (x86)\obs-studio\bin\32bit\obs32.exe".

3. Select the application and click `Add`.

4. Redo Step 4 and 5 of the steps listed above.