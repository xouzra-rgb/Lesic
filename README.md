# Lesic

**Lesic** is an independent, Windows-first desktop music player project maintained by **wiyan-381player**.

Lesic is developed from the open-source [BitChord Desktop Revived](https://github.com/Bntagaaa/BitChord-Desktop-Revived) project. It aims to preserve the useful playback and desktop functionality of its upstream foundation while building a distinct product identity, interface, and experience.

> Lesic is an independent community project and is not affiliated with or endorsed by the BitChord project or its contributors.

## Project direction

- Prioritize a stable, complete Windows desktop application before beginning Android development.
- Redesign the interface and user experience so Lesic has a recognizable identity of its own.
- Use a centralized design system and theme system for consistent styling.
- Support user-selected visual references as input for interface design decisions.
- Explore PC-exclusive interactive album artwork, including hover motion and click-to-flip interactions that reveal track metadata.
- Preserve reliable playback, user data, settings, and existing core functionality while improving the product.

The current roadmap is documented in [docs/ROADMAP.md](docs/ROADMAP.md).

## Development status

Lesic is under active development. Windows packaging has been built and smoke-tested locally, but this repository still needs to be synchronized with the complete local source tree. Do not treat this repository as a published release or production-ready distribution until source synchronization, testing, and release documentation are complete.

## Building

The project uses Gradle and Kotlin/Compose Multiplatform. On Windows, from the project root:

```powershell
.\gradlew.bat :desktopApp:run
```

Build and packaging tasks may depend on the local Windows toolchain and native components. Check the project Gradle configuration and documentation before assuming that every optional native feature is available.

## License

Lesic is distributed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](LICENSE).

This project is derived from BitChord Desktop Revived. Upstream copyright notices, license notices, and third-party license obligations must be preserved. See [NOTICE](NOTICE).

## Credits

- Lesic project and modifications: **wiyan-381player**
- Upstream foundation: [BitChord Desktop Revived](https://github.com/Bntagaaa/BitChord-Desktop-Revived)
