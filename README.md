# AIOStreams Custom Formatters

Custom formatters for [AIOStreams](https://github.com/Viren070/AIOStreams) - a Stremio addon aggregator.

## ⭐ Stellar Format

A detailed, user-friendly format designed for easy readability. Instead of cryptic technical tags, Stellar translates everything into common names that anyone can understand at a glance.

### Features

- **5-Star Quality Ratings** - Instantly see quality tier:
  - ⭐⭐⭐⭐⭐ 4K Ultra HD
  - ⭐⭐⭐⭐☆ 2K QHD
  - ⭐⭐⭐☆☆ Full HD
  - ⭐⭐☆☆☆ HD
  - ⭐☆☆☆☆ SD

- **Human-Readable Names** - No more guessing what technical tags mean:

| Technical | Displays As |
|-----------|-------------|
| HEVC / x265 | H.265 |
| AVC / x264 | H.264 |
| DV | Dolby Vision |
| Atmos | Dolby Atmos |
| TrueHD | Dolby TrueHD |
| DTS-HD MA | DTS Master Audio |
| DTS-X | DTS:X |
| EAC3 / DD+ | Dolby Digital+ |
| AC3 / DD | Dolby Digital |
| Bluray Remux | Lossless BD |
| WEB-DL | Streaming |
| WEBRip | Web Capture |

- **Clean Layout**
  - Emoji section labels for quick scanning
  - Separate lines for size & runtime
  - Filename shown at the bottom
  - Seadex badges (🏆 Best / 🥈 Alt Best)
  - Stream type icons: 🌐 P2P · 📰 Usenet · 📡 Live

### Preview

![Stellar Format Preview](previews/stellar-preview.png)

## Installation

1. Go to AIOStreams settings
2. Navigate to Formatter section
3. Copy the **Name** template from `formatters/stellar/name.txt`
4. Copy the **Description** template from `formatters/stellar/description.txt`
5. Save and enjoy!

## Formatters

| Name | Description | Preview |
|------|-------------|---------|
| [Stellar](formatters/stellar/) | User-friendly format with star ratings | [Preview](formatters/stellar/README.md) |

## Contributing

Feel free to submit your own formatters via Pull Request!

## License

MIT License - Feel free to use and modify.
