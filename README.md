# Tacta

We built Tacta at a hardware hackathon in London to explore how a wearable could give DeafBlind people cues through touch.

![Tacta prototype](renders/device.png)

For the demo, we picked one bus journey. While you walk to the stop, a distance sensor checks for objects ahead and a microphone listens for sirens. Both run locally on an ESP32-S3.

Once you stop, a phone camera reads the signs on approaching buses. It’s looking for the 88 to Clapham Common.

The prototype uses two buzzers to play the planned vibration patterns as audible tones.
