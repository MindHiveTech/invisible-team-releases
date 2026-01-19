# Invisible Team Method - Release Assets

This repository hosts downloadable assets for the **Invisible Team Method** ebook.

## Downloads

Visit the [Releases](https://github.com/MindHiveTech/invisible-team-releases/releases) page to download:

- **PDF Ebook** - The complete Invisible Team Method guide
- **Templates & Worksheets** - Downloadable resources referenced in the book
- **Checklists & Cheat Sheets** - Quick reference materials

## Release Structure

Each release includes:

| File | Description |
|------|-------------|
| `invisible-team-method-vX.Y.Z.pdf` | The complete ebook |
| `downloads-vX.Y.Z.zip` | All downloadable assets in one archive |
| `manifest.json` | List of all assets with metadata |
| `checksums.txt` | SHA256 checksums for verification |
| Individual files | Templates, worksheets, and other resources |

## Using the Downloads

### From the PDF

The ebook contains clickable links that download resources directly from this repository.

### Direct Download

You can also download assets directly:

**Latest release:**
```
https://github.com/MindHiveTech/invisible-team-releases/releases/latest/download/FILENAME
```

**Specific version:**
```
https://github.com/MindHiveTech/invisible-team-releases/releases/download/vX.Y.Z/FILENAME
```

## Verifying Downloads

To verify file integrity:

```bash
# Download checksums
curl -LO https://github.com/MindHiveTech/invisible-team-releases/releases/latest/download/checksums.txt

# Verify a file
sha256sum -c checksums.txt --ignore-missing
```

## About

The Invisible Team Method is a comprehensive guide to building systems that multiply your effectiveness through strategic delegation, automation, and team empowerment.

For more information, visit [MindHive Tech](https://mindhive.tech).

---

*This repository is automatically updated when new versions of the ebook are released.*
