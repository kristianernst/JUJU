<p align="center">
  <img src="Mai/Resources/Assets.xcassets/AppIcon.appiconset/AppIcon.png" width="104" height="104" alt="Juju wearing pink headphones">
</p>
<h1 align="center">JUJU</h1>
<p align="center"><strong>A little DJ for your iPhone that learns your taste and dances with you.</strong></p>

> “Play some jazz.”<br>
> “A little slower.”<br>
> “Save this as a playlist.”

Tap Juju to talk or type in **Ask anything**. Juju remembers what’s playing, so you can change the mix mid-song. Stand your phone up, tap **Dance with me**, and take turns leading. Your iPhone tracks the moves on device.

Juju uses Apple Music and runs its DJ on your phone by default. You can [connect ChatGPT](research/agent/connections.md) for longer conversations. [See what gets shared](research/agent/conversation/PRIVACY.md).

## Build & Install on iPhone

You’ll need iOS 26+, a Mac with Xcode 27.2 and its Metal Toolchain, and an Apple Music subscription for playback.

```sh
brew install xcodegen
scripts/fetch-voice.sh   # optional, 134 MB
xcodegen generate
open Mai.xcodeproj
```

Select the **Mai** target, choose your signing team and a unique bundle ID, then [enable MusicKit](https://developer.apple.com/help/account/services/musickit). Run on your iPhone and tap **Play my mix**.

### Other services, for personal builds

For [YouTube Music and Spotify](research/agent/connections.md#music-without-a-mac), use `xcodegen generate --spec project-personal.yml`. Playing YouTube Music inside Juju requires the [Mac bridge](bridge/README.md).

[How the DJ works](research/agent/harness.md) · [Running the tests](AGENTS.md) · [MIT license](LICENSE)

[Pi and TypeBox](Mai/Resources/PhonePi-Licenses.txt) are MIT licensed. [Phonon](Mai/Resources/PhononVoice/NOTICE.md) uses Apache 2.0. Song data is CC0. Third-party logos belong to their owners.
