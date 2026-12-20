# Lemma for Mac

A local LaTeX editor and TeXShop companion. Write in UTF-8, check the PDF alongside your source and review spoken mathematics before insertion.

**[Get the latest signed Mac disk image](https://github.com/sanjitkmisra/lemma-mac/releases/latest)** · [Sample project](site/example.zip) · [Expected PDF](site/example.pdf)

## First steps

1. Open the DMG and drag Lemma into Applications. Launch it from there. The Start Here guide on the disk image also works offline.
2. Open the example and change a word. Press ⌘R to refresh or ⌘T to typeset. Save your source with ⌘S and export a PDF separately.
3. Prefer TeXShop? Launch Lemma once and use TeXShop → Services → Insert Math with Lemma from a source window.

The universal app targets macOS 13 and later. Local speech requires supported English assets and microphone approval. Apple Intelligence features require a supported Mac running macOS 26 or later with the model available. No paid account is required for the editor. Use MacTeX → Set Up MacTeX for the optional full suite.

## Updates and support

Choose Lemma → Check for Updates. This repository hosts the signed Sparkle feed, public downloads and documentation. To update from older versions, quit Lemma and replace the app in Applications. MacTeX updates separately.

For help, [open an issue](https://github.com/sanjitkmisra/lemma-mac/issues) with a small, shareable example and your macOS and Lemma versions. Issues are public. Omit unpublished work, credentials and personal information.

## Components

Lemma is independent of the TeX Users Group and the projects below. Individual assets retain their own licenses. See [notices](notices) and the app’s Resources directory.

- [Tectonic](https://github.com/tectonic-typesetting/tectonic) and selected files from its [TeX Live bundle](https://data1b.fullyjustified.net/tlextras-2022.0r0.tar). Individual package sources and licenses are available from [CTAN](https://ctan.org/pkg).
- [TeXShop](https://pages.uoregon.edu/koch/texshop/obtaining.html) 5.57 supplies the unmodified [command completion text](notices/CommandCompletion.txt) with its [notice](notices/TeXShop-notice.txt) and [GPL](notices/GPLv2.txt).
- [SyncTeX](https://github.com/jlaurens/synctex) for source and PDF synchronization.
- [Sparkle](https://sparkle-project.org/) 2.11.0 for signed updates.
