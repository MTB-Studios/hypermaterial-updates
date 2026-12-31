# Hypermaterial updates

The update server of Hypermaterial. Phones read `updates.json`, check its signature against the certificate of their own updater, and load only files whose size and SHA-256 match the list.

- `updates.json`, `updates.json.sig`: what is current, and its signature
- `updater-*.apk`: the updater
- `*.json` with a number: extensions. Some hold values only, others a script that runs in a sealed process on the phone; [EXTENSIONS.md](EXTENSIONS.md) says how to write one.
- `dev.json`, `dev.json.sig`: versions that are still being tried. The list and its files (release `early`) are encrypted, and only invited phones can open them.
- The interface and AIanywhere (`ai-*.apk`) are attached to the [releases](https://github.com/MTB-Studios/hypermaterial-updates/releases), one file for each kind of processor.

There is nothing here that belongs to a phone maker. The apps contain open source work, among it React Native, Hermes, Reanimated, Gesture Handler and Skia (MIT and BSD), Kotlin and AndroidX (Apache 2.0), iroh (MIT or Apache 2.0), LiteRT-LM and the Anthropic Java SDK (Apache 2.0), ncnn and Real-ESRGAN (BSD), Snapdragon Game Super Resolution (BSD, changed), Phosphor Icons (MIT), and the typefaces Commissioner and Anybody (OFL). The full texts are in the interface under Settings, About.
