# RandoMon by Tru3 — Official Release v1.0.0

**Randomize. Customize. Track. Play.**

Welcome to the first official public release of **RandoMon by Tru3**, a free, all-in-one Pokémon randomization and live tracking application designed for casual players, challenge runners, content creators, and livestreamers.

RandoMon brings multiple generations of Pokémon randomization, automated live party tracking, customizable streaming overlays, and advanced Pokémon color randomization together in one unified application.

No subscriptions. No paid features. Just a better way to experience Pokémon.

---

## Key Features

### Pokémon Randomization

Randomization support across Generations 1–9, with available settings varying by game and generation.

- Randomized starter Pokémon
- Randomized wild encounters
- Randomized trainer Pokémon
- Randomized Pokémon typings
- Randomized abilities
- Randomized moves and movesets
- Randomized base stats
- Randomized evolutions
- Impossible evolution adjustments
- Additional game-specific customization options
- Integrated randomization engines
- Automatic randomized game exports

### Live Party Tracking

Automatically track your Pokémon party in supported games without manually updating your streaming overlay.

- Automatic party detection
- Real-time Pokémon party updates
- Pokémon sprite and artwork integration
- Supported alternate forms and shiny Pokémon
- Automatic party slot updates
- Emulator integration
- Customizable streaming overlays
- OBS Studio and TikTok LIVE Studio compatibility
- Designed for Nuzlockes, randomized playthroughs, and other Pokémon challenges

Live tracking availability and functionality vary by game, emulator, and supported game version.

### Advanced Color Randomization

Experience Pokémon with completely new appearances through RandoMon's integrated color randomization engines.

Unlike traditional recoloring tools that primarily rely on hue shifting, RandoMon features independent color replacement and dynamic type-based recoloring.

**Available color modes:**

| Mode | Description |
|---|---|
| Unchanged | Retains the game's existing Pokémon colors. |
| Random Hue Shift | Applies randomized hue adjustments to Pokémon colors. |
| Random Color Replacement | Generates new color combinations for Pokémon. |
| Type-Based Color Replacement | Generates color palettes based on each Pokémon's resulting typing, including randomized typings. |

Additional features include:

- Multiple color palettes for each Pokémon type
- Dual-type color combinations
- Normal and shiny Pokémon recoloring
- Supported alternate forms and Mega Evolutions
- Consistent body and facial texture recoloring on Nintendo 3DS
- Automatic integration with randomized game exports
- Optimized native texture processing
- Adjustable processor utilization for Nintendo 3DS recoloring

### Color Randomization — Supported Games

Color randomization is available across **24 Pokémon titles**.

| Generation | Supported Games |
|---|---|
| Generation III | Ruby, Sapphire, Emerald, FireRed, LeafGreen |
| Generation IV | Diamond, Pearl, Platinum, HeartGold, SoulSilver |
| Generation V | Black, White, Black 2, White 2 |
| Generation VI | X, Y, Omega Ruby, Alpha Sapphire |
| Generation VII | Sun, Moon, Ultra Sun, Ultra Moon |
| Generation VIII | Brilliant Diamond, Shining Pearl |

### Optimized Performance

RandoMon includes optimized processing engines designed to reduce randomization and texture processing times while maintaining system responsiveness.

Nintendo 3DS color randomization supports three processing configurations:

- **1 Processing Unit:** Minimal system resource utilization.
- **4 Processing Units:** Balanced performance and resource utilization. Recommended for most users.
- **8 Processing Units:** Increased performance for more capable systems.

During development, native processing reduced full-roster Nintendo 3DS color randomization from approximately 48 minutes to under one minute for the color-processing stage on the development system.

Actual performance varies depending on hardware, game selection, and randomization settings.

---

## Installation Instructions

**IMPORTANT: This release uses a segmented installer. You must download every installer file listed under the Assets section.**

The installer is separated into multiple files to accommodate GitHub's individual file size restrictions.

1. Download `RandoMon_by_Tru3_Setup.exe`.
2. Download **ALL** accompanying `RandoMon_by_Tru3_Setup-*.bin` files.
3. Place every downloaded installer file into the same folder.
4. Do not rename, extract, or individually open the `.bin` files.
5. Run `RandoMon_by_Tru3_Setup.exe`.
6. Follow the on-screen installation instructions.
7. Launch RandoMon by Tru3 and begin configuring your games.

**The installation will not complete if any required installer segment is missing.**

Required Java and .NET runtimes, integrated randomization engines, and application dependencies are bundled with the installer to simplify installation.

The automatically generated GitHub source code archives are not the application installer.

---

## System Requirements

- Windows 10 or Windows 11 (64-bit)
- Sufficient available storage for installation and randomized game exports
- Legally obtained Pokémon game files
- A compatible emulator for applicable features

A modern multi-core processor, SSD storage, and at least 8 GB of RAM are recommended. Additional memory and storage may improve performance when randomizing larger Nintendo 3DS and Nintendo Switch games.

Emulators and Pokémon game files are not included.

---

## Streaming Compatibility

RandoMon is designed with content creators in mind and supports integration with streaming software, including:

- OBS Studio
- TikTok LIVE Studio
- Other compatible window and browser capture applications

**TikTok LIVE Studio users:** If RandoMon's overlay appears blank when using window capture, launch RandoMon before opening TikTok LIVE Studio.

---

## Known Limitations

This is the first official public release. Although extensive development testing has been performed, some limitations may remain.

- Feature availability varies by Pokémon generation, game version, and emulator.
- Some alternate Pokémon forms or specialized textures may retain their original colors.
- Randomly generated color combinations may occasionally produce unusual appearances or reduced contrast.
- Nintendo 3DS and Nintendo Switch randomization may require substantial temporary storage.
- Live tracking requires compatible emulator configurations and supported game versions.
- Pokémon menu icons, tracker artwork, and other static sprites may retain their original colors when 3D models are recolored.
- Individual game configurations and uncommon combinations of randomization settings may produce unexpected behavior.

Users are encouraged to retain backups of their original game files and save data.

---

## Bug Reports and Feedback

Community feedback is greatly appreciated and will help improve future releases.

If you encounter an issue, please open a report through the **Issues** section of this repository.

When submitting a bug report, please include:

- Pokémon game and generation
- Game version
- Emulator name and version
- Randomization settings used
- Description of the issue
- Steps to reproduce the issue
- Screenshots, error messages, or diagnostic logs, if available

Please do not upload copyrighted game files, encryption keys, or sensitive personal information.

Feature suggestions and general feedback are also welcome.

---

## Credits and Acknowledgments

**RandoMon by Tru3**
Developed and maintained by Tru3.

RandoMon incorporates and builds upon the work of multiple independent developers and open-source projects within the Pokémon modding and emulation communities.

Special thanks to the developers and contributors behind:

- Universal Pokémon Randomizer ZX
- Universal Pokémon Randomizer FVX
- pk3DS
- pkNX
- BDSP Texture Recolor Tool
- SPICA
- Ohana3DS and Ohana3DS Rebirth
- Python
- Qt and PySide6
- Eclipse Adoptium
- Microsoft .NET
- PyInstaller
- Inno Setup

Third-party components remain subject to their respective licenses and copyright notices.

---

## Disclaimer

RandoMon by Tru3 is an independent, unofficial, fan-developed application. It is not affiliated with, endorsed by, or sponsored by Nintendo, Game Freak, Creatures Inc., or The Pokémon Company.

Pokémon and all associated characters, names, designs, and trademarks belong to their respective rights holders.

RandoMon does not distribute copyrighted Pokémon game ROMs, BIOS files, or encryption keys. Users are responsible for obtaining and using their game files legally.

This software is provided as-is, without warranties or guarantees. Use at your own discretion.

---

## A Message from the Developer

RandoMon was created to bring Pokémon randomization, live tracking, streaming tools, and visual customization into a single application without requiring players to manage numerous separate programs.

After extensive development, testing, optimization, and countless randomized Pokémon encounters, I am excited to finally make RandoMon available to the community.

RandoMon is completely free to download and use.

Whether you're starting your first randomized adventure, attempting a difficult Nuzlocke, or streaming your next Pokémon challenge, I hope RandoMon makes your experience even better.

Thank you for downloading, playing, and supporting the project.

**Happy randomizing!**

— Tru3
