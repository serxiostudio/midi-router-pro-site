<p align="center">
  <img src="img/icon.png" width="96" height="96" alt="MIDI Router Pro icon">
</p>

<h1 align="center">MIDI Router Pro for Android</h1>

<p align="center">
  <strong>Your phone becomes a MIDI router.</strong><br>
  Free Android app that routes USB and Bluetooth MIDI from your keyboards and controllers to your hardware synths and samplers, and to the synth apps installed on the same device. Switch channels live.
</p>

<p align="center">
  <a href="https://github.com/serxiostudio/midi-router-pro-site/releases/latest"><strong>⬇ Download the latest APK</strong></a>
  ·
  <a href="https://serxiostudio.github.io/midi-router-pro-site/">Website</a>
  ·
  <a href="https://github.com/serxiostudio/midi-router-pro-site/issues">Report a bug</a>
</p>

<p align="center">
  <img src="img/dashboard.jpg" width="200" alt="Main screen: target channel, engine running and traffic monitor">
  <img src="img/devices.jpg" width="200" alt="Device configuration: destination ports and Bluetooth MIDI device">
  <img src="img/mixer.jpg" width="200" alt="Per-channel volume mixer">
</p>

## What it does

Plug a MIDI keyboard and one or more synths into your Android phone, over a USB OTG adapter or Bluetooth LE MIDI. MIDI Router Pro sends everything you play to every synth you choose, on the channel you pick. Tap another channel, or press a key on your keyboard, to switch sounds in the middle of a song.

- **USB and Bluetooth MIDI:** USB OTG devices, Bluetooth LE MIDI devices (found and reconnected by the app) and other MIDI apps on the phone.
- **Virtual synths too:** play synth apps installed on the same phone or tablet, with no hardware synth needed. Any app that accepts MIDI from other apps works, such as FluidSynth MIDI.
- **One keyboard, many synths:** send to several destinations at once and merge several keyboards.
- **Channel remapping:** all input goes out on the target channel (1–16).
- **Switch channels from your keyboard:** map a key to each channel (MIDI Learn). Mapped keys switch, they don't sound.
- **Keeps routing in the background**, with the screen off, through a native Android engine and a persistent notification with a Stop button.
- **Mixer:** volume per channel (CC 7).
- **Panic**, automatic All Notes Off on channel change, SysEx filter and MIDI clock passthrough.
- **Presets:** save and load your whole setup as a JSON file.
- **Remembers your routes:** unplug a device and plug it back in, and its routes come back.
- Built-in manual in English and Spanish. No account, no ads, no data collection.

## Requirements

- Android 6.0 or later.
- For cables: a USB OTG adapter or hub (and a USB MIDI interface for 5-pin DIN gear).
- For wireless: Bluetooth LE MIDI devices.

## Install

1. On your phone, download `MIDI-Router-Pro-vX.Y.Z.apk` from the [latest release](https://github.com/serxiostudio/midi-router-pro-site/releases/latest).
2. Open it and allow installing from your browser or file manager when Android asks.
3. Tap **Install**. Updates install over the previous version and keep your settings.

## Is the download safe?

The app is closed source and distributed only from this repository and its website. Every APK is signed with the same key and scanned on VirusTotal (the report is linked on the website).

- Signing certificate SHA-256: `b4ce95f918a7dc2a6379be356b04e7370282336892bc3fab9f6a6439fe9be98a`
- Each release lists the SHA-256 of its APK.

## Español

**Tu móvil se convierte en un router MIDI.** App gratuita para Android que envía el MIDI de tus teclados y controladores, por USB o Bluetooth, a tus sintes y samplers físicos y a los sintes virtuales instalados en el propio móvil, en el canal que elijas, y te deja cambiar de canal en directo. Sigue funcionando en segundo plano con la pantalla apagada. [Descarga el APK](https://github.com/serxiostudio/midi-router-pro-site/releases/latest) · [Web](https://serxiostudio.github.io/midi-router-pro-site/)

## License and privacy

Free for personal and professional use. Please download it only from this repository or the website, and don't redistribute or modify the APK. See the [license, privacy policy and open source notices](https://serxiostudio.github.io/midi-router-pro-site/legal.html).

This repository hosts the website and the signed APK releases; the app's source code is not public.

If the app is useful to you, you can [buy me a coffee on Ko-fi](https://ko-fi.com/serxio).
