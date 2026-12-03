# Beam

A Gadgetbridge client for LightOS.

Beam shows health data from fitness wearables (sleep, heart rate, activity) right on the Light Phone III. The name comes from a light beam, and from beaming the data to the phone.

## How it works

- Starts with the Garmin Fenix 7X, synced through Gadgetbridge, the open-source app that talks to wearables locally with no cloud account.
- Aims to support the many devices Gadgetbridge supports.
- Everything stays on the phone. Read-only, no account, no cloud sync.

## Status

Early. The Light SDK doesn't give third-party tools Bluetooth access yet, so we're already building the framework outside the SDK in the meantime.
