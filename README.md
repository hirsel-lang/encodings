# encodings

`hirsel.ai/encodings@1` converts bytes and Unicode labels to text for wire
formats and identifiers. It depends only on `std@1` and needs no authority.

```sh
hirsel add github:hirsel-lang/encodings --as enc
```

```hirsel
@test
fn identifiers() -> Result[(), ()] {
    let wire = enc.base32.encode(b"foo", enc.base32.Standard, enc.base32.Padded)
    assert(wire == "MZXW6===")
    assert(result.unwrap(enc.base58check.decode("3vQB7B6MrGQZaxCuFg4oh")) == b"hello world")
    let parsed = result.unwrap(enc.bech32.decode("A1LQFN3A"))
    assert(parsed.hrp == "a" && parsed.variant == enc.bech32.Bech32m)
    assert(result.unwrap(enc.punycode.encode_domain_label("bücher")) == "xn--bcher-kva")
    Ok(())
}
```

Each decoder returns a `Result` with its module's `Error` type. Encoders
return a `String` directly when every input is representable, otherwise a
`Result`. The examples unwrap known fixtures. Handle errors for external data.

## Base32

`base32.encode(data, alphabet, padding)` and
`base32.decode(text, alphabet, padding)` take `Standard` or `Hex` and
`Padded` or `Unpadded`. RFC 4648 input must be uppercase, with exactly
the selected padding. An incomplete byte with nonzero unused bits returns
`NonCanonical`. An impossible symbol count returns `InvalidLength`.

`base32.encode_crockford(data)` packs bytes most-significant bit first and
zero-fills the final five-bit group. It emits no padding or check symbol.
`decode_crockford(text, skip_hyphens)` accepts either case, maps I and L
to 1 and O to 0, and optionally skips hyphens. The tail rules still apply.

## Base58 and Base58Check

`base58.encode(data, alphabet)` and `base58.decode(text, alphabet)` take
`Bitcoin` or `Flickr`. Each leading zero byte becomes one leading `1`.
Whitespace and excluded digits are errors. Conversion takes quadratic time
in the worst case, so bound untrusted inputs to the identifier size.

`base58check.encode(payload)` uses Bitcoin's alphabet and appends the first
four bytes of double SHA-256. Include any version bytes in the payload.
`base58check.decode(text)` returns that payload after checking the checksum.
The checksum detects transcription errors and provides no authentication.

## Bech32 and Bech32m

`bech32.encode(hrp, data, variant)` takes `Bech32` or `Bech32m` and a
`Bytes` value containing one number from 0 to 31 per byte. Output is
lowercase. `decode(text)` returns a `Decoded` with lowercase `hrp`,
checksum-free `data` and the verified `variant`. Check the expected HRP
and variant for the application. For example, BIP 350 uses Bech32 for
witness version 0 and Bech32m for versions 1 through 16.

Both operations reject mixed case and require 1 to 83 printable ASCII
characters (33 to 126) in the HRP. The default total limit is 90 characters.
`encode_limit(hrp, data, variant, limit)`, `decode_limit(text, limit)` and
`decode_bytes(raw, limit)` take an explicit maximum for other protocols.

Use `convert_bits(data, 8, 5, true)` for bytes to words and
`convert_bits(words, 5, 8, false)` for the inverse. The inverse rejects
excess padding and nonzero discarded bits.

## Z85 and Ascii85

`base85.encode_z85(data)` needs complete four-byte blocks.
`decode_z85(text)` needs complete five-character groups.
`encode_ascii85(data, framed)` optionally adds Adobe's `<~` and `~>`.
`decode_ascii85(text)` accepts either paired delimiters or bare text and
ignores whitespace. Full zero blocks must use `z`. Partial blocks use two
to four digits whose prefix must match the zero-extended bytes. Both
decoders reject groups above 0xffffffff.

## Punycode

`punycode.encode(text)` and `punycode.decode(text)` implement RFC 3492
on Unicode scalars, including the trailing delimiter for nonempty all-basic
input. Basic characters retain their case. Encoded digits accept either
case and are emitted lowercase without optional case flags. Invalid
scalars, truncated deltas and arithmetic overflow are errors.

`encode_domain_label(label)` passes ordinary ASCII labels through, reserves
the `xn--` prefix and adds it to encoded non-ASCII labels.
`decode_domain_label(label)` recognizes the prefix case-insensitively.
These helpers enforce a single nonempty label, ASCII letters, digits and
interior hyphens for the ASCII portion, and the 63-byte wire limit.
Apply IDNA mapping, normalization and Unicode policy separately.

## Streaming text

`text.auto()` decodes UTF-8, UTF-16LE, UTF-16BE, UTF-32LE and UTF-32BE with
longest-BOM-first detection (`FF FE 00 00` before `FF FE`), stripping any
detected byte-order mark and defaulting to UTF-8 when none is present.
`text.with_encoding(encoding)` pins an explicit encoding without stripping a
leading `U+FEFF`, and is required for `Windows1252` (strict Unicode
`CP1252.TXT`, rejecting `0x81`, `0x8D`, `0x8F`, `0x90` and `0x9D`) and
`Latin1` (`0x00..=0xFF` to `U+0000..=U+00FF`). `text.feed` and `text.finish`
stream arbitrary chunk boundaries and return exact zero-based byte offsets
and maximal-subpart lengths on invalid bytes, lone surrogates or truncated
tails. `text.decode`, `text.decode_as` and `text.detect_bom` wrap the same
engine for complete buffers.

## Verification

Run `hirsel fmt --check .`, `hirsel check .`, `hirsel test . --all --rerun` and
`hirsel audit --frozen`. [NOTICES.md](NOTICES.md) identifies the reference
vectors and their licenses.

Every upstream row at the pinned revisions is checked: the 32 BIP 173 and 41
BIP 350 test vectors, the 21 rows of Bitcoin Core's
`base58_encode_decode.json`, the 19 RFC 3492 section 7.1 samples, and the 14
RFC 4648 section 10 Base32 and Base32hex vectors. The section 10 Base64 and
Base16 vectors are skipped because those encodings live in `std.base64` and
`std.hex`.
