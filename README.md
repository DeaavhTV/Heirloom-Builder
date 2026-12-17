# Heirloom Builder

Heirloom Builder creates a Windows Heirloom installation from your own supported game .nup. The portable Windows release provides the Builder app, Python, and the native build tools.

## Install Heirloom

1. Get the latest Heirloom ZIP from [Heirloom releases](https://github.com/DeaavhTV/heirloom-releases/releases/latest) and extract it into the folder where you want to play.
2. Run Heirloom.exe and choose **Install game**. Select your own .nup when asked.
3. Confirm **Install Builder**. Heirloom downloads and verifies Builder, then builds the game files locally beside the launcher.

For standalone use, extract the portable Windows ZIP from this repository’s Releases page, keep its tools folder beside HeirloomBuilder.exe, and open the app. It can build into a folder you choose.

## Source

The Builder source and build scripts are in the **Heirloom-Builder-0.1-Source.zip** release asset. The WPF project is under builder/HeirloomBuilder. The prebuilt Windows ZIP also contains the tools and support files used at runtime.

Game input files, extracted base RomFS, translated game executables, and saves stay on your PC.
