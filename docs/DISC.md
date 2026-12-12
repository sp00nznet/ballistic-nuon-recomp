# Ballistic disc layout

Measured with `mperecomp info` on the USA/Europe disc.

| File | Size | What |
|---|---|---|
| `NUON/nuon.run` | 3,562,530 | the program: Bles wrapper (1,136 bytes) + MPE COFF |
| `NUON/nuon.dat` | 182,837,248 | game data, format not yet examined |
| `NUON/nuon.n16` | 202,752 | not yet examined |

COFF: one `sysram` section, 0x365660 bytes at 0x80010000 (entry), plus an
empty `comm` section at 0x80000000. Single-section titles keep all their
MPE-0 code in main RAM, which is what makes this a good first target.

## Code

`mperecomp dis` decodes the straight run of code from the entry point to
about 0x800772b8 (119,525 packets) with the same text as the SDK disassembler.
The rest of `sysram` is data. The most common instructions are `mv_s`, `add`,
`ld_s`, `st_s`, `rot`, `bits`, `jsr` and `bra`.
