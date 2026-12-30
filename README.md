# Battlefield 4 for iPhone and iPad · Build your own IPA

Build **Battlefield 4** (Xbox 360, 2013) as a native iOS app from your own discs. GitHub supplies the Mac, so you can start the build from a phone. No emulator and no JIT. This port covers the campaign only.

**[Open the phone build guide](https://ibuhs.github.io/xbox360-ipa/#Battle4iOS)** · [Create a private copy](https://github.com/ibuhs/xbox360-ipa/generate) · [Battlefield 4 on PortLibrary](https://portlibrary.com/port/battlefield-4-ios/)

The port is the work of [ibuhs](https://github.com/ibuhs/Battle4iOS). This repository is the [xbox360-ipa](https://github.com/ibuhs/xbox360-ipa) builder with Battlefield 4 already selected. The game files have to come from discs you own.

## What you need

- A free GitHub account
- Both Xbox 360 discs as full, unpacked ISO images. Disc 2 is enough for the build, but the campaign also needs the HD Content from Disc 1
- An iPhone or iPad on iOS or iPadOS 26 or later, which the Metal renderer needs
- Your own signing or sideloading tool
- A computer with Python 3 to copy the HD Content out of Disc 1

| Disc (USA/Europe) | Media ID | Version | Used for |
| --- | --- | --- | --- |
| Disc 2 | `48D23B6E` | 0.0.0.5 | The four files for the build, and the ISO to play |
| Disc 1 | `5B5505FA` | 0.0.0.5 | Only the HD Content package |

Other revisions are refused, because the files are checked by SHA-256. Disc 1 has files with the same names but different contents, so take all four from Disc 2.

## Build

1. **Create a private copy.** Make a new repository from the [builder template](https://github.com/ibuhs/xbox360-ipa/generate) and choose **Private**. The build does not run in a public repository.
2. **Prepare the game.** In your copy, open **Actions → 1. Prepare game → Run workflow** and enter `Battle4iOS`. This imports the port and creates a draft release.
3. **Get the four files.** Open the [phone build guide](https://ibuhs.github.io/xbox360-ipa/#Battle4iOS), tap **Choose ISO from Files** and pick your Disc 2 image. The page reads the image on your device and does not upload it. Keep the file names exactly like this:
   - `Default.xex`
   - `BF.Splash.xex`
   - `BF.Main.xex`
   - `Engine.BuildInfo.xex`
4. **Start the build.** In your copy, open **Releases** and edit the `game-input` draft. Attach all four files in the **Attach binaries** box and wait until every upload has finished. Then choose **Publish release**. The build starts by itself.
5. **Download your IPA.** Open **Actions → 2. Build unsigned IPA**, select the finished run and download **unsigned-ipa** under **Artifacts** within three days. Unzip it once.

Our own run took just over five minutes. macOS runners use up the included Actions allowance faster than Linux ones, so check your [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) first.

## Install and play

1. Copy the HD Content out of Disc 1. On a computer, download this repository and run this in its `port` folder:

   ```sh
   python3 tools/extract_hd_content.py '/path/to/Battlefield 4 Disc 1.iso' packages
   ```

   It writes one file, `454109BA00000000` (1.9 GB).
2. Sign the IPA and install it.
3. Copy these two files into the app's Documents folder:
   - your Disc 2 image, named exactly `Battlefield 4.iso`
   - `454109BA00000000`
4. Open **Battlefield 4** from the Home Screen. The first launch installs the HD Content, deletes the copy and prepares the shaders.

Use a gamepad if you can. The touch controls work too: tap **Layout** to move the buttons.

## Status

These are the results ibuhs reports for the port. A build made on GitHub may behave differently.

| Area | State |
| --- | --- |
| Campaign | The first mission, Baku, was played on an iPhone Duo and a Mac. Later missions have not been tried |
| Frame rate | Up to 30 FPS in the menus, the game's cap. 23.9 to 29.8 FPS in Baku on an iPhone Duo |
| Saves | Continuing from a checkpoint works |
| Multiplayer | Not available. The game asks for an Xbox Live sign-in |

A new effect can pause the game for up to 0.9 seconds the first time it is drawn. The [port's own README](port/README.md) covers controls, settings, performance and technical details.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| A file is missing in the guide | Choose the full ISO of Disc 2, not Disc 1 or an extracted folder |
| "Different game revision" | Compare the media ID of your disc with the table above |
| The build stops at the file check | Check that all four files are listed under the `game-input` release with their original names. Add the missing one, then choose **Re-run jobs** |
| No build after publishing | Check that your copy is private, then run **2. Build unsigned IPA** on `main` |
| The game asks for content or the multiplayer disc | The HD Content is not installed. Copy `454109BA00000000` into the app's Documents folder and open the app again |

## Keep game files private

The four `.xex` files and the finished IPA contain the game's code. Keep them in your private copy, and never attach them to a public repository, an issue or a chat.

## Credits

- Port and builder: [ibuhs](https://github.com/ibuhs)
- Recompilation: [ReXGlue](https://github.com/rexglue/rexglue-sdk)
- Metal renderer: based on XeniOS and Xenia

The imported files keep their original notices. Battlefield and all related names belong to their respective owners. This project is not affiliated with them, Microsoft or Apple.
