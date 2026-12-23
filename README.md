# Obscure Systems Games DB for MiSTer - Sega VMU

**Testing candidate.** Physical gameplay validation is pending.

Sega Dreamcast VMU handheld game and demo .vms files, including the local downloaded collection and MAME svmu catalog. The unofficial October 2026 VMU core is available through the [MiSTer Ongo collection](https://github.com/OngoGablogian/MiSTer_Ongo). Core-specific loader behavior and game compatibility require MiSTer testing. Firmware .bin files, VMU metadata sidecars and complete-card/save containers stay in source storage. The current MAME audit covers 77 distinct dumped cartridge hashes, with 2 exact hashes still missing. Additional variants are deduplicated by full SHA-1. The review catalog records remaining gaps and compatibility flags.

### Installation

```ini
[ajgowans/osgdb-vmu]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-vmu/db/db.json.zip
```
