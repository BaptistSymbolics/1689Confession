# 1689 Baptist Confession of Faith

## Downloads

[Versioned releases can be found here.](https://github.com/BaptistSymbolics/1689Confession/releases)

## Project Overview

This project serves as a collaborative, open-source hub for maintaining and preserving the 1689 Baptist Confession of Faith (Second London Baptist Confession) in its original language. Our goal is to provide a publicly accessible, freely distributable version of this important theological document that can be improved and shared by the community.

For a modernized-language edition, see [1689ConfessionModern](https://github.com/BaptistSymbolics/1689ConfessionModern).

## Background

The Second London Baptist Confession of Faith was first published in 1677 and formally adopted by Particular Baptist churches meeting in London in 1689. It is closely based on the Westminster Confession of Faith (1646), modified to reflect Baptist convictions regarding believer's baptism, congregational church government, and religious liberty.

### This Edition

This edition preserves the original 17th-century language of the confession:
- 32 chapters, 160 paragraphs
- Original verb forms, pronouns, and vocabulary retained
- Verse references expanded to full book names
- Structured in TOML format for version control and programmatic use

## Features

- Structured data maintained in TOML format
- Version-controlled document history
- Publicly accessible PDF generation
- Open collaboration model
- Creative Commons licensed

## TOML Structure

Each paragraph is a separate TOML file in `src/`. The format uses `[[sections]]` blocks to create numbered footnotes:

```toml
chapter = "1"
chapter_title = "Of the Holy Scriptures"
paragraph = "1"

[[sections]]
text = "The Holy Scripture is the only sufficient, certain, and infallible"
verses = ""
[[sections]]
text = "rule of all saving Knowledge, Faith and Obedience;"
verses = "2 Timothy 3:15,16,17; Isaiah 8:20"
```

Sections concatenate with spaces at render time. Each section's `verses` field becomes a footnote.

## License

This project is released under the Creative Commons Zero v1.0 Universal (CC0-1.0) license.

[![License: CC0-1.0](https://licensebuttons.net/l/zero/1.0/80x15.png)](http://creativecommons.org/publicdomain/zero/1.0/)

You are free to:
- Use the document for any purpose
- Modify and distribute the work
- Use commercially or non-commercially

## Contributing

Contributions are welcome! Please open an issue or submit a pull request with your suggestions.

## Contact

For questions, suggestions, or discussions, please open an issue in the GitHub repository.
