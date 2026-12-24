<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg"><img src=".github/readme/hero-light.svg" alt="NBNote: one canvas for everything. Beside it, a hand-drawn robot arm." width="100%"></picture>
</p>

<p align="center">
NBNote is a note app for Windows and Linux, made for the pen.<br>
Handwriting, PDFs, pictures and typed text share one infinite canvas.<br>
<b>Simple when you start. Flexible when you need more. Fast either way.</b>
</p>

<p align="center">
<sub>The first release is in preparation. <a href="https://github.com/NBits-App/NBNote/releases">Releases</a> · <a href="docs/getting-started.md">Getting started</a> · <a href="docs/agents.md">CLI and MCP</a> · <a href="docs/de.md">Deutsch</a></sub>
</p>

## One canvas for everything

The canvas has no edge. Zoom out to see everything at once, or right into a single word.

<picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/zoom-dark.webp"><img src=".github/readme/zoom-light.webp" alt="Animation: the view zooms out from a sundial note until dozens of pages of handwriting, formulas and drawings are visible, then dives into a tiny note written inside a drawing of the earth." width="100%"></picture>

Pick up the pen and write, there is nothing to set up. When you need more, put a PDF on the canvas, work something out beside it, add a picture and type the rest.

<picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/canvas-dark.webp"><img src=".github/readme/canvas-light.webp" alt="NBNote with a note about sundials. Handwritten remarks point out a PDF you can write on, typed text, handwriting and a picture." width="100%"></picture>

<table>
<tr>
<td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/text-dark.webp"><img src=".github/readme/text-light.webp" alt="A heading, a list and a table on the canvas, with a handwritten note" width="100%"></picture><br><b>Typed text in Markdown</b><br>Headings, lists and tables, anywhere on the canvas.</td>
<td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/diagram-dark.webp"><img src=".github/readme/diagram-light.webp" alt="Diagram of connected shapes with a handwritten remark" width="100%"></picture><br><b>Diagrams</b><br>Connect shapes and write your remarks beside them.</td>
</tr>
<tr>
<td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/pdf-dark.webp"><img src=".github/readme/pdf-light.webp" alt="PDF page with a circled formula and hour" width="100%"></picture><br><b>PDFs with your marks</b><br>Export an annotated copy. The original file stays as it was.</td>
<td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/views-dark.webp"><img src=".github/readme/views-light.webp" alt="NBNote window split into two views of the same note" width="100%"></picture><br><b>Two places side by side</b><br>Split the window and see two parts of the same note.</td>
</tr>
</table>

## Full pen support

Pressure, tilt and rotation, with five tools that each make their own kind of line.

<picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/pens-dark.webp"><img src=".github/readme/pens-light.webp" alt="Real lines from NBNote, drawn with the five tools. Pen: press harder for a wider line. Brush: soft colour that builds up. Pencil: tilt it to shade. Calligraphy pen: turn the pen, turn the nib. Marker: colour that lets words through." width="100%"></picture>

## Fast by design

<table>
<tr>
<td width="33%" align="center" valign="top"><h3>Opens instantly</h3></td>
<td width="33%" align="center" valign="top"><h3>Stays smooth when it gets full</h3></td>
<td width="33%" align="center" valign="top"><h3>Native app, written in Rust</h3></td>
</tr>
</table>

## Your ink suits the paper

Every ink colour has a light and a dark side, so your handwriting stays easy to read.

<img src=".github/readme/paper.svg" alt="Animation: the border between light and dark paper moves across a handwritten calculation, and the ink changes its colours with it" width="100%">

## Your notes are files

A note is a `.nbnote` file on your own disk. A project is an ordinary folder. You can write offline without an account. Use **Save a copy…** to back up an open note. Before copying a file in your file manager, save it and close the note. Keep a second copy elsewhere. A local recovery draft may be newer than the file.

## Connections and privacy

Pasting or dropping a web address on the canvas can load the page, follow redirects and fetch a preview image. These sites receive your IP address and the requested URL, including query parameters. Access to private network destinations requires permission.

A paired command-line client can use the view and actions you approve. You can revoke access. Update checks contact GitHub. Use manual checks under Settings → General → Updates to avoid background checks. See [privacy](https://nbits.app/privacy/#nbnote).

Drafts, preferences and technical diagnostics stay in the local profile. NBNote does not upload crash reports. For private reports, see the [security policy](.github/SECURITY.md).

## Using NBNote

- [Getting started](docs/getting-started.md) covers installation, your first note, backups and updates.
- [Examples](docs/examples.md) walks through the notes shown above.
- [CLI and MCP](docs/agents.md) explains how to grant an agent access to one view and end the session.
- [Deutsch](docs/de.md) · [CLI und MCP auf Deutsch](docs/cli-de.md)

## Downloads and support

Find packages and checksums under [Releases](https://github.com/NBits-App/NBNote/releases) and the changes in each version in the [changelog](CHANGELOG.md). There is no public package yet. GitHub’s automatic archives contain this documentation and its images only.

For help, contact [info@nbits.app](mailto:info@nbits.app). Include your platform, version and steps to reproduce the problem. Keep personal notes and access codes private. See [security reporting](.github/SECURITY.md).

## Rights

NBNote is proprietary. Read the [terms of use](docs/terms-en.md) for private, educational and commercial use. See the [rights notice](LICENSE.md) for documentation, media and third-party components.
