# Installation on LG G8X

This setup was tested on the LG G8X LM-G850EMW (mh2lm) with the August 12, 2026 AxionOS 2.8 Oneira Vanilla build and Droidspaces 7.3.0. It runs Umbrel inside Android. The boot image expects the same ROM and device. Keep a copy of your current working boot image so you can restore it from Fastboot.

Download the boot image and the ARM64 Umbrel archive from the [preview release](https://github.com/dpksh22-art/umbrel-droidspaces-lg-g8x/releases/tag/v0.1.0-preview). Compare each SHA-256 hash with the release notes before using the files.

## 1. Test the kernel from RAM

1. Install Android Platform Tools on your computer and connect the unlocked phone with a USB data cable.
2. Enter the bootloader and run the commands below. Note the current slot. On the tested phone it was a.
3. Wait for Android to start, unlock the phone, and open KernelSU Next Manager v3.4.2. Confirm that it shows Working.
4. Open Droidspaces and grant root when prompted. Under **Settings → Requirements → Check Requirements**, verify root, PID namespaces, and IPC namespaces. Keep SELinux enforcing.

    fastboot devices
    fastboot getvar current-slot
    fastboot boot axion-2.8-mh2lm-kernelsu-next-droidspaces-boot.img

The temporary boot lasts until the next reboot.

## 2. Import Umbrel and open the dashboard

1. Copy the adapted Umbrel ARM64 tar.xz archive to Downloads on the phone.
2. In Droidspaces choose **Containers → Add → Install from file**, then select the archive.
3. Name the container **umbrel**, choose **NAT**, and set its static IPv4 address to **172.28.37.77**, which the archive expects. Keep IPv6 disabled.
4. Choose **Internal** storage and a **16 GiB sparse image**. Review the summary and install. Wait for extraction and then tap **Start**.
5. On the phone, open [http://172.28.37.77/](http://172.28.37.77/) and create your own Umbrel account. The container may take a minute to start serving the page.

The logged-in dashboard and App Store catalog worked on the test phone. Launching a newly installed app was still unverified. Docker also logged a network namespace bind failure for its Tor proxy.

## 3. Install the kernel permanently

Once the temporary test passes, reboot into Fastboot and check the active slot again. The following commands apply when Fastboot reports slot a. They write the boot partition and reboot without formatting userdata.

    fastboot getvar current-slot
    fastboot flash boot_a axion-2.8-mh2lm-kernelsu-next-droidspaces-boot.img
    fastboot reboot

After the reboot, verify that KernelSU Next and Droidspaces still pass their checks. Start Umbrel again if needed.
