# Paperust

Open-source e-reader firmware in Rust for [Xteink](https://www.xteink.com) e-paper readers: the
X4 Pro, and the X3 and X4. It reads EPUB, FB2, HTML, Markdown and text, takes books over Wi-Fi,
and runs in a simulator on a PC.

**[Install from the browser](https://paperust.com/install/)** ·
[Documentation](https://paperust.com) ·
[Features](https://paperust.com/features/) ·
[Roadmap](https://paperust.com/roadmap/) ·
[Releases](https://github.com/paperust/paperust/releases)

<p>
  <img src="https://paperust.com/screens/home.png" alt="The home screen with the cover, title and author of the current book" width="180">
  <img src="https://paperust.com/screens/reader.png" alt="A book page: justified text with hyphenation, page number and file name" width="180">
  <img src="https://paperust.com/screens/book-menu.png" alt="The book menu with the table of contents" width="180">
  <img src="https://paperust.com/screens/clock.png" alt="The clock while on external power" width="180">
</p>

> [!WARNING]
> Early development. Paperust has run on the X4 Pro only, never on an X3 or X4. Keep your current
> firmware in the other slot of the reader; the installer shows both slots and lets you choose.

## Repositories

**The product**

- [paperust](https://github.com/paperust/paperust): the firmware, the application and the PC simulator
- [paperust-site](https://github.com/paperust/paperust-site): the documentation and the web installer

**Libraries, of use to any Rust program**

- Books: [paperust-formats](https://github.com/paperust/paperust-formats) (EPUB, FB2, HTML, Markdown, text),
  [paperust-doc](https://github.com/paperust/paperust-doc) (document events)
- Text: [paperust-text](https://github.com/paperust/paperust-text) (shaping, bidi, search),
  [paperust-layout](https://github.com/paperust/paperust-layout) (lines and pages),
  [paperust-hyphen](https://github.com/paperust/paperust-hyphen) (hyphenation),
  [paperust-fonts](https://github.com/paperust/paperust-fonts) (bitmap fonts)
- Hardware: [paperust-epd](https://github.com/paperust/paperust-epd) (e-paper panels),
  [paperust-drivers](https://github.com/paperust/paperust-drivers) (touch, battery and clock chips)
- Pictures and network: [paperust-image](https://github.com/paperust/paperust-image) (BMP, JPEG, PNG in little memory),
  [paperust-net](https://github.com/paperust/paperust-net) (HTTP, Calibre, LocalSend, IPP, OPDS, mDNS)

Problems and ideas: [issues of paperust](https://github.com/paperust/paperust/issues), or write to [contact@paperust.com](mailto:contact@paperust.com). An independent
project, not affiliated with Xteink. Licensed under MIT or Apache-2.0.
