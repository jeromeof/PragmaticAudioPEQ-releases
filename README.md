# Pragmatic Audio PEQ

**A system-wide parametric EQ for your headphones.** Load a correction for your headphones (OPRA, AutoEq and the measurement
sites), edit it, make your own, and hear it on everything you play. Made by [Pragmatic Audio](https://www.pragmaticaudio.com/).

![Music from any app passes through Pragmatic Audio PEQ on its way to your headphones or speaker](images/peq-concept-illustration.jpg)

This repository holds the **downloads** (see [Releases](../../releases)). The source is not published here. The full write-up,
with every screen explained, is on the website:
**[Pragmatic Audio PEQ: the article](https://www.pragmaticaudio.com/articles/2026/10/pragmatic-audio-peq/)**.

## What's new in 1.0.6 (build 68)

The Mac download below is build 68.

- **Smart EQ and Auto EQ**, redesigned around the Pragmatic preference range, and **Design an EQ for this device**, fitted
  to what a DAC or dongle can hold.
- **Virtual speakers**: load a room response to hear your headphones as speakers in a room, with a Level trim (iPhone,
  iPad and Mac).
- **Channels**: swap left and right, play in mono, or set the balance (iPhone, iPad and Mac).
- **Measurement EQ**: adjust the target (tilt, bass, treble, ear gain).
- New live views: **Waterfall** and **Flight**. Settings > Experiments has a frequency sweep and the Research screen.
- **Audio stream details** on iPhone and iPad now show the PEQ latency (the delay the app adds, now and on average) and
  the latency iOS reports for the output itself (build 67).
- **The limiter only steps in when it has to**: on the Mac the volume is now set before the limiter, so below full volume
  it rarely needs to act, and the stream details show how many peaks it turned down and by how much (build 68).
- **Added filter**: Virtual speakers and Convolution take a second WAV file, such as a target conversion filter, on top of
  the room response (build 68).
- **Windows (Microsoft Store)**: the Equalizer APO guide checks that Equalizer APO is set up on a playback device, with a
  button to open its Configurator, and Settings has **Start the setup again** (build 68).

Each release page has the notes for that build.

## Downloads

Please try them and report what you find in [Issues](../../issues).

| Platform | Get it | Status |
|---|---|---|
| **macOS** (Apple silicon and Intel, macOS 14 or newer) | [1.0.6 (68) DMG](https://github.com/jeromeof/PragmaticAudioPEQ-releases/releases/download/macos-v1.0.6/Pragmatic-Audio-PEQ-1.0.6-build68.dmg) · [release notes](../../releases/tag/macos-v1.0.6) | Signed by KONECKTA LIMITED; app and DMG notarized and stapled. |
| **Windows 11** | [Microsoft Store](https://apps.microsoft.com/detail/9P6JN35GP30D) (works through Equalizer APO) · [full version 1.0.5 installer](../../releases/tag/windows-v1.0.5) | The full version installs its own audio component and needs administrator rights. |
| **Android** | [Google Play](https://play.google.com/store/apps/details?id=com.pragmaticaudio.pragmatic_audio_peq) | |
| **iPhone and iPad** (iOS 27 or later) | [Download on the App Store](https://apps.apple.com/us/app/pragmatic-audio-peq/id6818329288) | Available on the App Store. A physical device is required for live audio routing. |

Each new Mac release includes a SHA-256 checksum file.

The Mac app checks this page once a day and tells you when a newer version is out.

### Installing on macOS

1. Open the `.dmg` and drag **Pragmatic Audio PEQ** to Applications.
2. The first time you open it, it offers to install its audio driver, a virtual output called **Pragmatic EQ**. macOS asks for an
   administrator password, and your sound pauses for a second while the audio service restarts. Nothing is recorded.
3. Choose **Pragmatic EQ** as your sound output (the app can do that for you), and what you play is equalised.

The app lives in the menu bar and can open at login. Allow notifications and background activity for **Pragmatic Audio PEQ
Recovery** so it can offer to reopen the app and restore sound after 10 seconds without a processing connection.

**Settings → Audio settings → Mac audio driver** offers manual driver removal and automatic cleanup after the app is moved
to the Trash. Existing driver installations need automatic cleanup enabled once; new driver installs include it. Allow roughly
1–2 minutes after trashing the app. The cleanup removes the driver and its installed cleanup helper; saved profiles and settings
are kept. **Uninstall Audio Driver…** is also available in the Mac menu.

### Installing on Windows 11

1. Download `PragmaticAudioPEQ-…-Setup.exe` and run it. It needs administrator rights: it installs the app and an audio
   processing object that Windows' audio engine loads.
2. **Windows will warn you** ("Windows protected your PC"), because the installer is not yet signed with a paid code-signing
   certificate. Choose **More info**, then **Run anyway**. You can compare the file with the one on this page if you want to be sure.
3. In the app, open **Settings > Windows audio** and turn it on for **your** playback device (it is off until you do). Windows
   asks for permission, and restarts Windows audio, which stops your players for a moment. The app presses play again for you; if
   your player stays paused or silent, press play or restart it. A tray icon keeps the app running with the window closed.

Limits for now: only stereo, 32-bit float, 48 kHz has been tested (44.1 kHz, multichannel, USB DACs and exclusive mode have not),
and a few audio drivers replace Windows' effects and may drop ours (the app tells you and offers to turn it back on). If
Smart App Control is on, Windows can block the unsigned installer outright. If the effect ever fails, the sound passes through
untouched and `C:\ProgramData\PragmaticAudioPEQ\apo.log` says why. The uninstaller removes everything it added.

### Android

Android is on [Google Play](https://play.google.com/store/apps/details?id=com.pragmaticaudio.pragmatic_audio_peq), so there is no APK to download here. There is no system-wide output to choose on Android, so the
EQ is attached to the audio of the players that announce themselves, which is how Wavelet and Poweramp Equalizer work.

## What it does

- **System-wide parametric EQ**, under any music app.
- **Load a PEQ** from [OPRA](https://opra.roonlabs.net/) (thousands of headphones and IEMs, every creator credited), from the
  measurement sites through their Export button, or from a `Filters.txt` file.
- **One PEQ editor**: drag the dots, change the width, type exact values, and hear every change live.
- **Make your own from a measurement**: pick a measurement of your headphones (Pragmatic Audio, Squiglink search, a picture
  of a graph or a `.txt` file), and **Smart EQ** or **Auto EQ** fits a PEQ to a target or preference range.
- **Make your own**: simple bass and treble, a fixed-band graphic EQ, an advanced editor, and **Uplifting PEQ**, a listening
  process that tunes the treble above 4 kHz to your own ears.
- **A bass and treble preference** that sits on top of any PEQ and any headphone.
- **A personalised library** you can export and import, and **pin to your headphones**, so they load their own PEQ when they
  connect.
- **A/B testing**, with volume matching, and a **blind test** with an exact result.
- **Effects**: crossfeed, a tube amp and vinyl.
- **Live visualisation**: eight views, including Visual PEQ, which shows what the EQ does to your music as it plays.
- **Headroom management**: the preamp is set from the filters, **Smart headroom** gives back volume where it safely can, and a
  limiter guards the peaks.
- **Devices with their own PEQ**: on Mac and Android, writes a PEQ to USB DACs and dongles that have one, and to LUXSIN and WiiM
  devices on your network.
- **In English, Dutch, French, Spanish, German, Italian, Chinese and Japanese.**

## A look

| | |
|---|---|
| ![Live Audio with Visual PEQ](images/peq-home-live-audio-visual-peq.jpg) | ![Loading a profile from OPRA](images/peq-opra-browser-model-list.jpg) |
| **Live Audio**: what you are hearing, and what the EQ is doing to it. | **Load**: OPRA's headphones and presets, with the creator credited. |
| ![The PEQ editor](images/peq-current-peq-personalised-selected.jpg) | ![Create](images/peq-create-menu.jpg) |
| **The editor**: one editor for every profile. | **Create**: Simple, Advanced or Uplifted. |
| ![Simple bass and treble](images/peq-create-simple.jpg) | ![Uplifting PEQ](images/peq-uplift-overview.jpg) |
| **Simple**: bass and treble, heard as you move them. | **Uplifting PEQ**: tune the treble to your own ears. |
| ![Library and pinning](images/peq-library-menu-pin.jpg) | ![A/B testing](images/peq-ab-testing.jpg) |
| **Library**: keep profiles, and pin one to your headphones. | **A/B testing**: with and without, level-matched. |
| ![Blind test results](images/peq-blind-test-results.jpg) | ![Effects](images/peq-effects-overview.jpg) |
| **Blind test**: does the PEQ really sound different? | **Effects**: crossfeed, tube amp and vinyl. |
| ![VU meters](images/peq-vu-meters.jpg) | ![The iPad in two panes](images/peq-ipad-landscape.jpg) |
| **Views**: VU meters, spectrum, spiral and more. | **iPad and big windows** get two panes. |

The screenshots are from the iPhone and iPad. The Mac, Windows and Android apps are the same app and look the same, with
the parts that need the platform's own audio (the output, the driver, the effect) adapted.

## Good to know

- It does not record, store or send your audio. OPRA's preset list is downloaded (about 1 MB) when you open Load.
- Uplifting PEQ is a listening aid, not a measurement. Check it with the blind test.
- Smart headroom trusts the limiter for the occasional peak. If your music is unusually bright and loud, use Safe.
- Vinyl and Tube Amp are effects inspired by real things, not models of specific equipment.

## Support

If it is useful to you, you can [buy Pragmatic Audio a coffee](https://buymeacoffee.com/pragmaticaudio). Bug reports and
suggestions are welcome as [Issues](../../issues) in this repository.

## Credits

Headphone corrections come from [OPRA](https://opra.roonlabs.net/) and its contributors (including oratory1990 and AutoEq),
credited in the app next to every preset. Measurements to design from are published by [Squiglink](https://squig.link/),
[Hangout Audio](https://graph.hangout.audio/) and Pragmatic Audio; the targets and preference ranges rest on the published
Harman research. Pragmatic Audio PEQ is not affiliated with any of them.
