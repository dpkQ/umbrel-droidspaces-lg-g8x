# Umbrel on LG G8X with Droidspaces

Device notes for running umbrelOS 2.1.0 Beta 3 in Droidspaces 7.3.0 on the LG G8X (LM-G850EMW, mh2lm) with AxionOS 2.8 and Linux 4.14.357.

## Kernel

Start with the matching AxionOS source and device configuration. Merge the supplied kernel configuration fragment and use the Droidspaces non-GKI guide for device-specific patches. The tested build also used KernelSU Next legacy commit 465490a26667ba4cf00b3be975a7e28e53978829 with manual hooks. The fragment assumes that integration is already present. Build a boot image using the ramdisk and device tree from the matching ROM.

Test the image using Fastboot temporary boot. In Droidspaces, open Settings, Requirements, then Check Requirements. Verify that root and PID and IPC namespaces pass.

- [Droidspaces kernel configuration](https://github.com/ravindu644/Droidspaces-OSS/blob/main/Documentation/Kernel-Configuration.md)
- [KernelSU Next legacy source](https://github.com/KernelSU-Next/KernelSU-Next/tree/465490a26667ba4cf00b3be975a7e28e53978829)

## Container setup

The phone test used an ARM64 Umbrel root filesystem adapted for Droidspaces. Import a prepared rootfs archive using **Containers → Add → Install from file**. The [preview release](https://github.com/dpksh22-art/umbrel-droidspaces-lg-g8x/releases/tag/v0.1.0-preview) includes the adapted rootfs, boot image, and matching kernel source.

The tested configuration used a 16 GiB sparse ext4 image on Android's F2FS storage and IPv4 NAT. The adapted rootfs expected the static container address 172.28.37.77. Start the container and browse to http://172.28.37.77/ from the phone.

## Verified on the LG G8X

- Droidspaces root, PID namespace, and IPC namespace checks passed.
- The Umbrel container started, the browser loaded the dashboard after account creation, and the App Store catalog loaded.
- An App Store install downloaded most of its image, but launching the app was not verified. Docker separately reported a permission error binding a network namespace for the Tor proxy.

This is an independent device setup. Refer to the upstream [umbrelOS repository](https://github.com/getumbrel/umbrel) for licensing and releases.

See the [installation guide](INSTALL.md) for temporary boot, container import, and permanent installation.
