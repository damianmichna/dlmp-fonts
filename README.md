# dlmp Sans & dlmp Mono

**Version 0.102** · [Download all fonts and the offline preview (ZIP)](https://github.com/damianmichna/schrift/archive/refs/tags/v0.102.zip) · [Try the fonts](#try-the-fonts) · [Windows](#windows) · [macOS](#macos) · [Ubuntu](#ubuntu)

![dlmp Sans in German, Polish and Bulgarian alongside dlmp Mono letters, digits and dimensions](dlmp-Leseprobe-0.102.svg)

**dlmp Sans** is a six-style family for letters, reports, invoices and technical drawings. **dlmp Mono** keeps every character the same width for identifiers, measurements and aligned columns. Both families support German, Polish and Bulgarian, including localized Cyrillic forms.

## Try the fonts

The interactive preview works offline without installing any fonts. GitHub displays the HTML source in the repository, so open the downloaded copy on your computer.

1. [Download the ZIP](https://github.com/damianmichna/schrift/archive/refs/tags/v0.102.zip) and extract it.
2. Open `dlmp-Leseprobe-0.102.html` from the extracted folder in your browser.
3. Select **Englisch** for the English sample or click the upper text to type your own. Use **0.101 anzeigen** to compare versions.

## Download individual fonts

For Windows, macOS and Ubuntu, choose **TTF**. OTF is an alternative desktop format. Install just one format per style to avoid duplicate entries. WOFF2 is for websites.

| Family | Style | Weight | Desktop | Web |
| --- | --- | ---: | --- | --- |
| dlmp Sans | Light | 300 | [TTF](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/TTF/dlmp-Sans-Light.ttf) · [OTF](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/OTF/dlmp-Sans-Light.otf) | [WOFF2](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/WOFF2/dlmp-Sans-Light.woff2) |
| dlmp Sans | Regular | 400 | [TTF](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/TTF/dlmp-Sans-Regular.ttf) · [OTF](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/OTF/dlmp-Sans-Regular.otf) | [WOFF2](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/WOFF2/dlmp-Sans-Regular.woff2) |
| dlmp Sans | Medium | 500 | [TTF](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/TTF/dlmp-Sans-Medium.ttf) · [OTF](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/OTF/dlmp-Sans-Medium.otf) | [WOFF2](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/WOFF2/dlmp-Sans-Medium.woff2) |
| dlmp Sans | Semibold | 600 | [TTF](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/TTF/dlmp-Sans-Semibold.ttf) · [OTF](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/OTF/dlmp-Sans-Semibold.otf) | [WOFF2](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/WOFF2/dlmp-Sans-Semibold.woff2) |
| dlmp Sans | Bold | 700 | [TTF](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/TTF/dlmp-Sans-Bold.ttf) · [OTF](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/OTF/dlmp-Sans-Bold.otf) | [WOFF2](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/WOFF2/dlmp-Sans-Bold.woff2) |
| dlmp Sans | Italic | 400 | [TTF](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/TTF/dlmp-Sans-Italic.ttf) · [OTF](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/OTF/dlmp-Sans-Italic.otf) | [WOFF2](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/WOFF2/dlmp-Sans-Italic.woff2) |
| dlmp Mono | Regular | 400 | [TTF](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/TTF/dlmp-Mono-Regular.ttf) · [OTF](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/OTF/dlmp-Mono-Regular.otf) | [WOFF2](https://github.com/damianmichna/schrift/raw/refs/tags/v0.102/WOFF2/dlmp-Mono-Regular.woff2) |

## Installation

The links download the files. Your operating system handles installation. If you already have version 0.101, remove or disable the old copies first. Both versions use the same family names. Reopen your apps after installation and look for **dlmp Sans** and **dlmp Mono** in the font menu.

### Windows

1. Download the ZIP, right-click it in File Explorer and choose **Extract All**.
2. Open the extracted `TTF` folder. Select the seven files or just the styles you want.
3. Right-click the selection and choose **Install**. If needed, open **Show more options** first.
4. Check **Settings → Personalization → Fonts** and search for `dlmp`.

[Microsoft’s font installation guide](https://support.microsoft.com/en-us/windows/experience/personalization/manage-fonts-in-windows)

### macOS

1. Double-click the ZIP in Finder and open the extracted `TTF` folder.
2. Open **Font Book** and drag the desired font files into its window.
3. Review any duplicate warnings and confirm installation if prompted. Search for `dlmp` in Font Book.

For a single style, double-click its TTF file in Finder and select **Install**. [Apple’s Font Book guide](https://support.apple.com/guide/font-book/install-and-validate-fonts-fntbk1000/mac)

### Ubuntu

Extract the ZIP. To install all seven styles for your account, open a terminal in the extracted folder containing `TTF` and run the following commands. No administrator access is required.

```sh
font_dir="${XDG_DATA_HOME:-$HOME/.local/share}/fonts/dlmp"
mkdir -p "$font_dir"
install -m 0644 TTF/dlmp-*.ttf "$font_dir/"
fc-cache -f "$font_dir"
fc-list | grep -i dlmp
```

The last command lists the installed styles. [GNOME’s per-user font guide](https://help.gnome.org/system-admin-guide/fonts-user.html)

## Using the fonts

- Start with **Sans Regular** at 10.5–11 pt for body text and **Semibold** for headings. Some apps list Light, Medium and Semibold as separate families.
- Set the text language to Bulgarian (`bg`) in apps that support OpenType localization. The lowercase **т** has a horizontal bar and a central stem.
- Compare **I l 1 ł** and **O 0** in the preview. The technical symbols **⌀ ∠ ⊥ ∥** are included in every style.
- When upgrading, check line and page breaks in existing documents. Version 0.102 introduces a single-storey **a**, rounder letterforms and revised spacing.

## Credits and license

dlmp Sans is based on Adobe [Source Sans 3.052](https://github.com/adobe-fonts/source-sans/releases/tag/3.052R). dlmp Mono is based on [Source Code Pro 2.042](https://github.com/adobe-fonts/source-code-pro/releases/tag/2.042R-u/1.062R-i/1.026R-vf) and uses Source Sans for selected Bulgarian forms. Original designs by Paul D. Hunt and Teo Tuominen. Adaptations by dlmp.

The fonts are distributed under the [SIL Open Font License 1.1](https://openfontlicense.org/open-font-license-official-text/). Each font file includes its copyright notices and the full license text.
