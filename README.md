# rivet-qsv

Intel's video circuits, through oneVPL (QSV), for
**[rivet](https://github.com/safewords/rivet-transcoder)**. Imported as `qsv`.

- **`qsv::QsvEncoder`**: AV1 (Arc, Meteor Lake and newer), H.264, H.265, and
  VP9 on the cards that code it.
- **`qsv::QsvDecoder`**: H.264, HEVC, AV1 and VP9, 8 and 10 bits. What the
  machine decodes is asked of the driver (`qsv::decode::probe_decode_caps`).

They are an `Encoder` and a `Decoder` of `rivet-backend`. The library is loaded
at run time (`libvpl.so.2`, `libvpl.dll`): there is no SDK to install, and it
builds on Linux, Windows and macOS. On Linux it needs Intel's VA-API driver to
run.

The smallest pictures an Arc A310 encodes, measured: AV1 and VP9 128×96, H.265
128×128, H.264 64×64 or less. A smaller H.265 picture is padded to 128 and the
bitstream carries the crop, so any size works. AV1 and VP9 have no crop that a
decoder applies, so a smaller picture is refused.

What a card's circuits refuse is not handled here. `rivet-codec` tries the next
way, and rivet's codecs on the card's general cores are not part of this crate.

[How the crates fit together](https://github.com/safewords/rivet-transcoder/blob/develop/docs/crates.md)

## Committing

Formatting, clippy (with its pedantic lints) and the tests are checked before
a commit, so that what is pushed has passed them. Turn the hook on once in
each clone:

```sh
git config core.hooksPath .githooks
```

It runs the commands in [`.githooks/checks`](.githooks/checks) when a commit
stages something they could judge, and refuses the commit at the first that
fails.
