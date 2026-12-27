# RAID Lantern

[日本語](README.ja.md)

RAID Lantern 0.2.0 monitors a Yottamaster PS400RC3 (JMicron JMB393) on macOS. Run it on the USB host or connect from a second Mac over SSH. English and Japanese are available in Settings.

[Download RAID Lantern 0.2.0](dist/RAID-Lantern-0.2.0.dmg) · [SHA-256](dist/RAID-Lantern-0.2.0.dmg.sha256) · [Read-only 0.1.0](dist/RAID-Lantern-0.1.0-preview.dmg)

## Start with monitoring

1. Use macOS 14 or later on Intel or Apple silicon. Install Python 3 via Xcode Command Line Tools on the host if needed. The app is ad hoc signed and has not been notarized by Apple. macOS may block launch.
2. Copy RAID Lantern.app to Applications. Keep a backup of any earlier build with the same filename. The 0.2.0 settings are separate from 0.1.0. Existing controller builds retain their bundle ID and settings.
3. In Settings choose This Mac for direct USB access. For Remote Mac, enable Remote Login on the host and configure non-interactive SSH with a verified host key. Discover volumes and select the intended APFS volume. Discovery expects USB ID `152d:0567` and media name `SSI H/W RAID5`.
4. Review capacity, mount state and recent matching USB and I/O events. Logs can be incomplete. An empty event list cannot establish disk health.

## Optional features and risks

- History, buzzer detection and live media use a separate feature host. Its installer in Contents/Resources registers a per-user launch agent. Verify the host key and grant only the operations needed. The microphone detects alarms and supplies live audio. The camera shows drive LEDs. Monitoring may continue after closing the viewer. Stop microphone monitoring in Settings before retiring the host.
- Remote controller access requires separate enrollment. Review the bundled installer before using it. It installs a privileged helper and a persistent passwordless sudo rule for that helper. Verify the pinned host key. macOS may request Keychain access for separate signing and host keys after updates. Check the requesting app and item before granting access.
- **Back up first.** Status, SMART and mute controller commands temporarily write to the physical array and verify restoration. Stop backups and unmount every array volume before these commands. If recovery is pending, stop and investigate before retrying. Mount and unmount commands affect availability.
- “Mute when a buzzer is detected” is opt-in and saved per host and target. It requires the connected app, an authenticated microphone host, mute permission and all RAID volumes unmounted. It does not unmount volumes automatically. Silencing an alarm can hide a continuing fault. Check the array before resuming use.
- Tested on one Intel Mac mini with an Apple silicon client. Detection through to silence during a real hardware alarm remains untested. Other enclosures and configurations have limited coverage.

## Thanks and feedback

This is a personal, unofficial companion project built around the existing JMicron RAID controller technology and inspired by the original RAID Manager utility. My thanks go to JMicron, Yottamaster and the original developers. I would be glad to see an updated official utility for current macOS versions.

Corrections, suggestions and reports from other setups are welcome in [Issues](https://github.com/sho-ee/raid-lantern/issues). Please share your enclosure model, controller if known, macOS version and observations. Remove hostnames, volume names, UUIDs, serial numbers and other private details from screenshots and logs before sharing.
