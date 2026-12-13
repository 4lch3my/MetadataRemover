# MetadataRemover

Scrub all EXIF, GPS, XMP, IPTC, comments, and ancillary metadata from your images locally in your browser — **without re-encoding or degrading pixel data**.

Working demo: https://peter-stewart.com/projects/MetadataRemover

## Architecture & Technical Overview

`MetadataRemover.html` is a single, self-contained HTML/CSS/JavaScript application with zero external runtime dependencies (aside from optional Google Fonts). All parsing, scrubbing, and verification execute 100% client-side in memory via `Uint8Array` container parsers (`window.MetadataEngine`).

Unlike canvas-only metadata removers that decode and lossily recompress JPEGs or alter color/alpha values, MetadataRemover performs **lossless binary segment stripping** for major image containers and automatically re-inspects every output file to verify zero residual metadata.

### Supported Formats & Stripping Behavior

| Format | Method | Preserved Byte-for-Byte | Stripped Segments / Chunks | Edge-Case Handling |
| :--- | :--- | :--- | :--- | :--- |
| **JPEG** | Lossless binary stream | `SOI`, `DQT`, `SOF0..15`, `DHT`, `DAC`, `DRI`, `DNL`, `EXP`, `SOS` + entropy-coded scans, `EOI` | `APP0` (JFIF), `APP1` (EXIF/XMP/Extended XMP), `APP2` (MPF & ICC*), `APP3..APP13` (incl. Photoshop IRB/IPTC), `APP14` (YCbCr), `APP15`, `COM`, post-`EOI` trailing bytes | Handles multi-scan progressive JPEGs, `0xFF 0x00` byte stuffing, `RST0..7` markers, and preserves Adobe `APP14` when `colorTransform !== 1` (RGB/CMYK/YCCK) to prevent color inversion. Warns when a non-1 EXIF `Orientation` tag is removed and offers one-click lossless PNG orientation baking. |
| **PNG / APNG** | Lossless chunk filter | `IHDR`, `PLTE`, `IDAT`, `IEND`, `tRNS`, `acTL`, `fcTL`, `fdAT` (with original CRCs) | `eXIf`, `tEXt`, `iTXt` (incl. XMP), `zTXt`, `tIME`, `pHYs`, color chunks (`iCCP`, `sRGB`, `gAMA`, `cHRM`, `cICP`)*, private/ancillary chunks, post-`IEND` trailing bytes | Preserves APNG animation frames (`acTL`/`fcTL`/`fdAT`) and alpha transparency (`tRNS`) untouched while removing AI generation prompts (`tEXt`/`iTXt`) and timestamps. |
| **WebP** | Lossless RIFF filter | `VP8 `, `VP8L`, `ALPH`, `ANIM`, `ANMF` | `EXIF`, `XMP `, `ICCP`*, unknown chunks, post-RIFF trailing bytes | Recomputes the exact little-endian `RIFF` payload size, clears EXIF/XMP/ICCP bits in `VP8X`, and omits `VP8X` automatically when only a single `VP8 ` or `VP8L` frame remains. |
| **GIF87a / 89a** | Lossless block filter | Header, Logical Screen Descriptor, Global/Local Color Tables, Image Descriptors + LZW data, `0xF9` GCE, `0x01` Plain Text, `NETSCAPE2.0` / `ANIMEXTS1.0` | `0xFE` Comments, `XMP DataXMP`, unknown Application/Extension blocks, post-`0x3B` trailing bytes | Preserves multi-frame animation timing and loop counts intact. |
| **Other (`BMP`, etc.)** | Lossless PNG fallback | Decoded RGBA pixels | All container metadata | Draws natural dimensions to an offscreen `<canvas>` and exports a verified-clean lossless PNG. |

*\*ICC color profiles (`APP2 ICC_PROFILE`, PNG `iCCP`/`sRGB`/`gAMA`/`cHRM`/`cICP`, WebP `ICCP`, GIF `ICCRGBG1012`) are stripped by default to produce an empty image, or optionally preserved via the **Preserve ICC color profile** toggle.*

### Built-In Binary Inspector & Post-Strip Verification

- **Inspect Tab**: Parses TIFF/EXIF IFD0, Exif Sub-IFD, GPS Sub-IFD (converting DMS coordinates to decimal latitude/longitude), IFD1 thumbnails, XMP XML attributes/elements, PNG `tEXt`/`iTXt`/`tIME`/`pHYs`, comments, and trailing EOF bytes.
- **Zero-Residual Guarantee**: After every strip operation, `MetadataEngine.stripBytes()` runs `inspectBytes()` on the generated output buffer to verify that zero metadata segments remain.

## Usage

1. Open [MetadataRemover.html](MetadataRemover.html) directly in any modern browser (no build step or server required), or serve the directory statically.
2. Drop, select, or paste (`Ctrl+V`) an image in the **Strip** tab to scrub metadata losslessly and download the clean output.
3. Use **Verify in Inspect** (or the **Inspect** tab) to confirm all EXIF, GPS, XMP, and ancillary chunks have been removed.
