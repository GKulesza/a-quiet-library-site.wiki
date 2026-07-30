# Languages

A Quiet Library is designed to support many writing systems without hard-coding any particular alphabet. New scripts can be added by supplying configuration files — no engine changes required.

---

## Current support

| Script | Status |
|--------|--------|
| Glagolitic | Supported |

The initial release supports Glagolitic. This is the script that shaped the design of A Quiet Library and its identity.

---

## Planned scripts

The engine architecture supports any writing system that can be described as a character mapping. The following scripts are under consideration for future releases:

- Greek
- Cyrillic
- Hiragana
- Katakana
- Hangul
- Hebrew
- Arabic
- Thai

Additional scripts may be added over time. Each script requires its own configuration, learning profiles, and reading content.

---

## How scripts work

A Quiet Library separates the writing system (the script itself) from the learning profile (how the script maps to a reader's known language). This means:

- One script can support multiple learning profiles for speakers of different languages
- A reader can switch between scripts without changing their profile
- New scripts can be added without duplicating profile definitions

---

## Related

- [About A Quiet Library](about.md)
- [Reading experience](reading-experience.md)
- [FAQ: Which languages are supported?](../support/faq.md#which-languages-are-supported)