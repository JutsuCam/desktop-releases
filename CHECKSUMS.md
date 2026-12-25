# JutsuCam SHA-256 checksums

[Latest Mac ZIP](https://github.com/JutsuCam/desktop-releases/releases/latest/download/JutsuCam-macOS-arm64.zip) · [Latest SHA-256 file](https://github.com/JutsuCam/desktop-releases/releases/latest/download/JutsuCam-macOS-arm64.zip.sha256) · [Installation guide](INSTALLATION.md)

Each release uses the same filename, `JutsuCam-macOS-arm64.zip`. Match the **version** before comparing hashes. For a version missing below, use the checksum file under **Assets** on its [GitHub release](https://github.com/JutsuCam/desktop-releases/releases).

## Mac ZIP checksums

### [v0.22.6](https://github.com/JutsuCam/desktop-releases/releases/tag/v0.22.6)

```text
6b375365245cbe8c333311e5c66b329f73c3790ad3cfbcdac065908a18f04775
```

### [v0.22.5](https://github.com/JutsuCam/desktop-releases/releases/tag/v0.22.5)

```text
8642996671e6ee086d68fb7c33ff85e90b6ee5bbba7c74969e0363dfd200a49b
```

### [v0.22.4](https://github.com/JutsuCam/desktop-releases/releases/tag/v0.22.4)

```text
5e8dea1e4ac4f8daea057cafbae1fea14be87128f169698497d03eaf2a8f7a8a
```

### [v0.22.3](https://github.com/JutsuCam/desktop-releases/releases/tag/v0.22.3)

```text
5d7bd89ead44f3e7beef65652a8bc0a422ae0233688f8926051de0c9f2032a29
```

### [v0.22.2](https://github.com/JutsuCam/desktop-releases/releases/tag/v0.22.2)

```text
493078f16f51da3c59f85796966e85aef6bb3ff2327daea28709e250935f63e0
```

### [v0.22.1](https://github.com/JutsuCam/desktop-releases/releases/tag/v0.22.1)

```text
4fa3ba9817d075b08e4fc4f19b40eb9d3c498db5ae159c09733b6761b2476ec7
```

### [v0.22.0](https://github.com/JutsuCam/desktop-releases/releases/tag/v0.22.0)

```text
27c073a6be88602fa8a7260cc2d853e77f6d1e898ca20de16973a7236c8701c0
```

## Verify your download

Save the ZIP and its matching `.sha256` file from the **same release** in your Downloads folder. Keep both original filenames. If your browser automatically unzips downloads, save a copy of the original ZIP first.

Open **Terminal** and run

```sh
cd ~/Downloads
shasum -a 256 -c JutsuCam-macOS-arm64.zip.sha256
```

If you see `JutsuCam-macOS-arm64.zip: OK`, the ZIP matches the published checksum. Continue with the [installation guide](INSTALLATION.md).

If you only have the ZIP, run the following command in your Downloads folder and compare all 64 characters with the hash for your version above.

```sh
shasum -a 256 JutsuCam-macOS-arm64.zip
```

**If verification fails, do not open the ZIP.** Check the version and filenames, then download both files again from the official release. If they still differ, contact [support@jutsucam.app](mailto:support@jutsucam.app).

A match confirms the ZIP has the expected contents. It does not establish the publisher’s identity or guarantee the app is safe.
