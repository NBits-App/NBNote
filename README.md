<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg"><img src=".github/readme/hero-light.svg" alt="NBNote: one canvas for everything. Beside it, handwritten notes for a weekend trip: a packing list, mountains with a tent and a small dog." width="100%"></picture></p>

<p align="center">
A note app for Windows and Linux.<br>
<a href="#download"><b>Download</b></a> · <a href="#features">Features</a> · <a href="docs/getting-started.md">Getting started</a> · <a href="docs/de.md">Deutsch</a>
</p>

## Download

<p align="center">
<a href="https://github.com/NBits-App/NBNote/releases/download/v0.1.0/NBNote-Windows-x64-Setup.exe"><img src=".github/readme/download-windows.svg" alt="Download for Windows" height="56"></a>
&nbsp;
<a href="https://github.com/NBits-App/NBNote/releases/download/v0.1.0/NBNote-Linux-x64.AppImage"><img src=".github/readme/download-linux.svg" alt="Download for Linux" height="56"></a>
</p>

<p align="center"><b>Beta 0.1.0.</b> <a href="https://github.com/NBits-App/NBNote/releases/download/v0.1.0/NBNote-Windows-x64-Portable.exe">Windows Portable</a> (manual updates) · Checksums and release notes under <a href="https://github.com/NBits-App/NBNote/releases">Releases</a>.<br>
Windows 11, 64-bit, installer (.exe) · Linux, 64-bit (x86-64), AppImage<br>
iPad, Mac and Android: coming later.</p>

> [!NOTE]
> NBNote is still in development. Keep backups in different places.

## As flexible as your thoughts.

A canvas for inspiration and notes.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/ideas-dark.webp"><img src=".github/readme/ideas-light.webp" alt="AI-generated images of a cabin, a slide, a wood joint, a satellite dish and a bridge with handwritten notes" width="84%"></picture></p>

## Think beyond the page.

PDF support built in.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/pdf-dark.webp"><img src=".github/readme/pdf-light.webp" alt="Page of a PDF about a robot arm with a circled bearing. Next to it a sketch of the bearing, the note: check clearance, and a handwritten calculation of the torque." width="100%"></picture></p>

## Then make a plan.

Text, pictures and diagrams in one place.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/plan-dark.webp"><img src=".github/readme/plan-light.webp" alt="Checklist for a bench test, a photo of the robot arm and a diagram: close gripper, egg ok?, lift, otherwise a new egg and less force" width="84%"></picture></p>

## All of this fits in one note.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/zoom-dark.svg"><img src=".github/readme/zoom-light.svg" alt="Animation: the view moves from the pictures to the PDF and the plan, zooms out until the whole canvas with its drawings, calculations and photos is visible, and dives into other places of it." width="100%"></picture></p>

## Side projects welcome.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/house-dark.webp"><img src=".github/readme/house-light.webp" alt="Sketch of a small dog house with a question mark, a mind map that ends with: buy milk!, and the dog house as a castle" width="100%"></picture></p>

## Room for long ideas.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/dog-dark.svg"><img src=".github/readme/dog-light.svg" alt="Animation: the view moves along a very long sausage dog under a very long dog house" width="100%"></picture></p>

## Full pen support.

Pressure, tilt and rotation.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/pens-dark.svg"><img src=".github/readme/pens-light.svg" alt="Real lines from NBNote. Pen: pressure. Brush: builds up. Pencil: tilt. Calligraphy pen: rotation. Marker: lets words through." width="100%"></picture></p>

## For bright ideas. And late nights.

<p align="center"><img src=".github/readme/theme.svg" alt="Animation: the border between light and dark paper moves across a drawing of a sundial and a moon, and the ink changes its colours with it" width="100%"></p>

## Features

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/canvas-dark.webp"><img src=".github/readme/canvas-light.webp" alt="The window of NBNote with a note about sundials. Handwritten remarks point out a PDF you can write on, typed text, handwriting and a picture." width="100%"></picture></p>

| | |
| --- | --- |
| **Full pen support** | Pressure, tilt and rotation |
| **Touch, keyboard and mouse** | Pinch to zoom, switch without a setting |
| **Markdown text** | Type anywhere on the canvas |
| **Shapes and diagrams** | Lines find their own way |
| **PDFs** | Write on them and next to them, export notes as PDF |
| **Pictures** | They move together with their notes |
| **Web links** | Drop one in and it becomes a card |
| **Split view** | Up to four views in one window |
| **Multiple windows** | One note can be open in several |
| **Projects** | Notes that belong together |
| **[Agent support](docs/agents.md)** | Let agents work on your canvas, through CLI and MCP |
| **Light and dark** | Ink and imported graphics adapt |
| **Works offline** | No account, files on your computer |
| **Lightweight and fast** | GPU rendering, Rust native, starts instantly |

## Your notes are files

A note is a `.nbnote` file on your own disk. A project is an ordinary folder. You can write offline without an account. Use **Save a copy…** to back up an open note. Before copying a file in your file manager, save it and close the note. Keep a second copy elsewhere. A local recovery draft may be newer than the file.

## Connections and privacy

Pasting or dropping a web address on the canvas can load the page, follow redirects and fetch a preview image. These sites receive your IP address and the requested URL, including query parameters. Access to private network destinations requires permission.

A paired command-line client can use the view and actions you approve. You can revoke access. Update checks contact GitHub. Use manual checks under Settings → General → Updates to avoid background checks. See [privacy](https://nbits.app/privacy/#nbnote).

Drafts, preferences and technical diagnostics stay in the local profile. NBNote does not upload crash reports. For private reports, see the [security policy](.github/SECURITY.md).

## Using NBNote

- [Getting started](docs/getting-started.md) covers installation, your first note, backups and updates.
- [Examples](docs/examples.md) shows three ways to use the canvas.
- [CLI and MCP](docs/agents.md) explains how to grant an agent access to one view and end the session.
- [Deutsch](docs/de.md) · [CLI und MCP auf Deutsch](docs/cli-de.md)

## Support

Find packages and checksums under [Releases](https://github.com/NBits-App/NBNote/releases) and the changes in each version in the [changelog](CHANGELOG.md). There is no public package yet. GitHub’s automatic archives contain this documentation and its images only.

Found a problem or have an idea? [Open an issue](https://github.com/NBits-App/NBNote/issues/new/choose). Issues are public, so keep personal notes and access codes out of them. For private questions, write to [info@nbits.app](mailto:info@nbits.app). Report security problems [privately](.github/SECURITY.md).

## Rights

NBNote is proprietary. Read the [terms of use](docs/terms-en.md) for private, educational and commercial use. See the [rights notice](LICENSE.md) for documentation, media and third-party components.
