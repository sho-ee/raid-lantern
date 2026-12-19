# RAID Lantern

[日本語](README.ja.md)

RAID Lantern is a small native macOS companion I built to check whether another Mac can see my Yottamaster PS400RC3 and which APFS volumes are mounted. The enclosure uses the JMicron JMB393 controller.

## What you can see in 0.1.0

- Whether macOS detects the selected RAID enclosure, its capacity, and the mount and capacity information for its APFS volumes.
- Recent USB and disk I/O events matching device identifiers in the host's macOS logs. Device identifiers can be reused after a disconnect.
- A compact native interface in English or Japanese.

This first preview is read-only. Controller-level status, per-bay SMART data, rebuild progress, buzzer detection and muting, camera access, and volume operations are excluded from this preview pending further work and testing. The event view keeps a limited history in memory while the app is running. macOS logs may be incomplete, and a detected enclosure or empty event list does not establish RAID health.

## Getting started

[Download 0.1.0 preview (DMG)](dist/RAID-Lantern-0.1.0-preview.dmg) · [SHA-256](dist/RAID-Lantern-0.1.0-preview.dmg.sha256)

Discovery currently requires the USB ID `152d:0567`, media name `SSI H/W RAID5`, and an APFS volume on the enclosure.

1. On the Mac connected to the enclosure, enable Remote Login for your account and make sure `/usr/bin/python3` is available (Xcode Command Line Tools may be required).
2. On the Mac running RAID Lantern, set up non-interactive, key-based SSH access and verify the host key using a trusted method. Confirm that you can connect using your chosen SSH alias or address.
3. Install RAID Lantern from the disk image. In Settings, enter the SSH alias, hostname or IPv4 address, click “Discover volumes,” then select an APFS volume on your RAID. Set any remote username in your SSH configuration. The app uses the selected UUID to identify the enclosure and periodically reads its status. No administrator privileges are required by the app.

The preview targets macOS 14 or later with Intel or Apple Silicon. The original project was developed against a Yottamaster PS400RC3 connected to an Intel Mac mini. I have tested the new read-only preview with simulated host responses only. Testing it against other enclosures and macOS configurations is still ahead of us.

The preview is ad hoc signed and has not been notarized by Apple. macOS may prevent it from opening under its default security settings.

## Thanks and feedback

This is a personal, unofficial companion project built around the existing JMicron RAID controller technology and inspired by the original RAID Manager utility. My thanks go to JMicron, Yottamaster and the original developers. I would be glad to see an updated official utility for current macOS versions.

Corrections, suggestions and reports from other setups are welcome in [Issues](https://github.com/sho-ee/raid-lantern/issues). Please share your enclosure model, controller if known, macOS version and observations. Remove hostnames, volume names, UUIDs, serial numbers and other private details from screenshots and logs before sharing.
