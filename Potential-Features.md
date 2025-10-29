# Custom Features Roadmap

This document outlines planned and implemented custom features for the Microsoft Edit fork.

## Text Transformation Features

Transform selected text into different case formats and clean up spacing issues.

- **Title Case Transform** - Capitalize the first letter of each word
- **Sentence Case Transform** - Capitalize only the first letter of sentences
- **Toggle Case** - Swap uppercase to lowercase and vice versa
- **Remove Extra Spaces** - Collapse multiple spaces into single spaces
- **Trim Whitespace** - Remove leading/trailing spaces from selected lines

## Text Manipulation

Powerful tools for reorganizing and formatting text selections.

- **Reverse Text** - Reverse the order of characters in selection
- **Sort Lines** - Sort selected lines alphabetically (ascending/descending)
- **Remove Duplicate Lines** - Delete duplicate lines from selection
- **Number Lines** - Add line numbers to selected text
- **Indent/Outdent Selected Lines** - Quick formatting helpers

## Developer-Friendly Features

Essential case conversion and encoding tools for developers.

### Case Conversions
- **Convert to Camel Case** - `thisIsCamelCase`
- **Convert to Snake Case** - `this_is_snake_case`
- **Convert to Kebab Case** - `this-is-kebab-case`
- **Convert to Pascal Case** - `ThisIsPascalCase`

### Encoding/Decoding
- **Encode/Decode Base64** - Quick encoding for selected text
- **URL Encode/Decode** - Encode special characters for URLs

## Productivity Features

Time-saving utilities for common editing tasks.

- **Word/Character Count** - Show statistics for selected text
- **Insert Date/Time Stamp** - Quick insertion at cursor
- **Generate Lorem Ipsum** - Placeholder text generator
- **Convert Tabs to Spaces / Spaces to Tabs** - With configurable size

## Advanced Text Operations

Sophisticated text manipulation for complex editing scenarios.

- **Wrap Text at Column** - Reflow text to specific width
- **Remove Line Breaks** - Join lines together
- **Add Prefix/Suffix to Lines** - Bulk text decoration
- **Find and Replace in Selection** - Scoped search/replace

---

## Implementation Status

| Feature Category | Status |
|-----------------|--------|
| Text Transformation | 🟡 In Progress |
| Text Manipulation | 🟡 In Progress |
| Developer Features | 🟡 In Progress |
| Productivity Features | ⚪ Planned |
| Advanced Operations | ⚪ Planned |

**Legend:** ✅ Complete | 🟡 In Progress | ⚪ Planned

## Contributing

Want to help implement these features? Check out our [Contributing Guidelines](CONTRIBUTING.md) and pick a feature to work on!

## Menu Structure

Features are organized under a new **Text** or **Tools** menu:
```
Text/Tools
├── Transform to UPPER CASE
├── Transform to lower case
├── Title Case Transform
├── Sentence Case Transform
├── Toggle Case
├── Remove Extra Spaces
├── Trim Whitespace
├── Number Lines
├── Sort Lines
├── Remove Duplicate Lines
├── Developer
│   ├── Convert to camelCase
│   ├── Convert to snake_case
│   ├── Convert to kebab-case
│   ├── Convert to PascalCase
│   └── Encode/Decode
│       ├── Encode to Base64
│       ├── Decode from Base64
│       ├── URL Encode
│       └── URL Decode
└── Advanced
    ├── Word/Character Count
    ├── Insert Date/Time
    ├── Wrap Text at Column
    └── Add Prefix/Suffix to Lines
```