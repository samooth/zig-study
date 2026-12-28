# Crypto Reference

Cryptographic primitives in Zig 0.16.0 and 0.17.0. Most AEAD, hash, HMAC,
HKDF, PBKDF2, Argon2, ML-KEM, and ML-DSA APIs are the same in both versions;
the 0.17 differences are noted below.

## AEAD (Authenticated Encryption)

`encrypt` takes output ciphertext buffer, tag pointer, plaintext, associated
data, nonce (by value), and key (by value). `decrypt` takes output plaintext,
ciphertext, tag (by value), AD, nonce, key and returns
`AuthenticationError!void`.

```zig
fn aeadExample() !void {
    const key: [32]u8 = @as([32]u8, @splat(7));
    const nonce: [12]u8 = @as([12]u8, @splat(9));
    const ad = "associated data";
    const plaintext = "secret message";

    const Aes = std.crypto.aead.aes_gcm.Aes256Gcm;
    var ciphertext: [plaintext.len]u8 = undefined;
    var tag: [Aes.tag_length]u8 = undefined;
    Aes.encrypt(&ciphertext, &tag, plaintext, ad, nonce, key);

    var recovered: [plaintext.len]u8 = undefined;
    try Aes.decrypt(&recovered, &ciphertext, tag, ad, nonce, key);

    // ChaCha20-Poly1305 uses a 12-byte nonce and the same 16-byte tag.
    const ChaCha = std.crypto.aead.chacha_poly.ChaCha20Poly1305;
    var ctag: [ChaCha.tag_length]u8 = undefined;
    var ckey: [ChaCha.key_length]u8 = @as([32]u8, @splat(3));
    const cnonce: [ChaCha.nonce_length]u8 = @as([12]u8, @splat(4));
    ChaCha.encrypt(&ciphertext, &ctag, plaintext, ad, cnonce, ckey);
}
```

- `std.crypto.aead.aes_gcm.Aes128Gcm` (key 16, nonce 12, tag 16) and
  `Aes256Gcm` (key 32).
- `std.crypto.aead.chacha_poly.ChaCha20Poly1305` (key 32, nonce 12);
  `XChaCha20Poly1305` has a 24-byte nonce.
- Never reuse a nonce with the same key. Tags are not optional.

## Hashing

All hash types expose `hash(msg, out: *[digest_length]u8, options)` and
streaming `init(options)`, `update(msg)`, `final(out)`.

```zig
fn hashExample() void {
    var sha256: [32]u8 = undefined;
    std.crypto.hash.sha2.Sha256.hash("abc", &sha256, .{});

    var sha512: [64]u8 = undefined;
    std.crypto.hash.sha2.Sha512.hash("abc", &sha512, .{});

    var sha3_256: [32]u8 = undefined;
    std.crypto.hash.sha3.Sha3_256.hash("abc", &sha3_256, .{});

    var shake: [32]u8 = undefined;
    std.crypto.hash.sha3.Shake256.hash("abc", &shake, .{});

    var blake3: [32]u8 = undefined;
    std.crypto.hash.Blake3.hash("abc", &blake3, .{});

    var blake2b: [32]u8 = undefined;
    std.crypto.hash.blake2.Blake2b256.hash("abc", &blake2b, .{});

    var blake2s: [32]u8 = undefined;
    std.crypto.hash.blake2.Blake2s256.hash("abc", &blake2s, .{});
}
```

Also available: `sha2.Sha224`, `Sha384`, `Sha512_256`; `sha3.Sha3_224`,
`Sha3_384`, `Sha3_512`; `blake2.Blake2b512`. `Sha1` and `Md5` exist for
legacy interoperability, not new designs.

## HMAC

HMAC types live under `std.crypto.auth.hmac`. SHA-2 variants are in the
`sha2` namespace; `create(out, msg, key)` is the one-shot API.

```zig
fn hmacExample() void {
    var mac: [32]u8 = undefined;
    std.crypto.auth.hmac.sha2.HmacSha256.create(&mac, "message", "key");

    var ctx = std.crypto.auth.hmac.sha2.HmacSha256.init("key");
    ctx.update("mes");
    ctx.update("sage");
    var mac2: [32]u8 = undefined;
    ctx.final(&mac2);

    var mac512: [64]u8 = undefined;
    std.crypto.auth.hmac.sha2.HmacSha512.create(&mac512, "message", "key");
}
```

`std.crypto.auth.hmac.HmacSha256` does **not** exist; use
`std.crypto.auth.hmac.sha2.HmacSha256`.

## Key Derivation

### HKDF

`extract(salt, ikm)` returns the PRK; `expand(out, context, prk)` writes the
output keying material (note the argument order: output first, context,
then PRK).

```zig
fn hkdfExample() !void {
    const Hkdf = std.crypto.kdf.hkdf.HkdfSha256;
    const prk = Hkdf.extract("salt", "input keying material");
    var okm: [64]u8 = undefined;
    Hkdf.expand(&okm, "application context", prk);
    _ = okm;

    // Incremental extract is also available:
    var ctx = Hkdf.extractInit("salt");
    ctx.update("input keying material");
    var prk2: [Hkdf.prk_length]u8 = undefined;
    ctx.final(&prk2);
}
```

`HkdfSha512` is the SHA-512 variant.

### PBKDF2

`std.crypto.pwhash.pbkdf2` is the function itself (not a namespace with a
nested `.pbkdf2`). Output key length is determined by the `dk` slice.

```zig
fn pbkdf2Example() !void {
    var dk: [32]u8 = undefined;
    try std.crypto.pwhash.pbkdf2(
        &dk,
        "password",
        "salt",
        100_000,
        std.crypto.auth.hmac.sha2.HmacSha256,
    );
    _ = dk;
}
```

The fifth argument is a comptime PRF type such as `HmacSha256` or
`HmacSha512`.

## Password Hashing (Argon2)

Argon2 params are `.t` (iterations), `.m` (KiB of memory), and `.p`
(parallelism), with optional `.secret` and `.ad`. Use `.argon2id` for new
passwords. `kdf` derives raw bytes; `strHash` produces a PHC-format string in
caller storage; `strVerify` validates it.

```zig
fn argon2Example(io: std.Io, gpa: std.mem.Allocator) !void {
    const params: std.crypto.pwhash.argon2.Params = .{
        .t = 2,
        .m = 19 * 1024,
        .p = 1,
    };

    var dk: [32]u8 = undefined;
    try std.crypto.pwhash.argon2.kdf(
        gpa,
        &dk,
        "password",
        "saltsalt",
        params,
        .argon2id,
        io,
    );

    var phc_buf: [256]u8 = undefined;
    const phc = try std.crypto.pwhash.argon2.strHash("password", .{
        .allocator = gpa,
        .params = params,
    }, &phc_buf, io);

    try std.crypto.pwhash.argon2.strVerify(
        phc,
        "password",
        .{ .allocator = gpa },
        io,
    );
}
```

Salt must be at least 8 bytes. `HashOptions.allocator` is an optional
`std.mem.Allocator` (required at runtime; returns `error.AllocatorRequired`
if null). 0.17 adds `std.crypto.pwhash.argon2.calcSize(params) usize` to
query scratch memory use.

## Post-Quantum: ML-KEM (Key Encapsulation)

NIST FIPS 203 parameter sets live directly under `std.crypto.kem.ml_kem`:
`MLKem512`, `MLKem768`, `MLKem1024`. `KeyPair.generate(io)` uses `io.random`.
`public_key.encaps(io)` returns an `EncapsulatedSecret` with `.ciphertext`
and `.shared_secret`; `secret_key.decaps(&ciphertext)` returns the shared
secret. `encaps` is infallible; `decaps` returns an error union.

```zig
fn mlKemExample(io: std.Io) !void {
    const KEM = std.crypto.kem.ml_kem.MLKem768;
    const kp = KEM.KeyPair.generate(io);
    const encapsulated = kp.public_key.encaps(io);
    const shared = try kp.secret_key.decaps(&encapsulated.ciphertext);

    // The sender keeps encapsulated.shared_secret; the receiver derives shared.
    _ = encapsulated.shared_secret;
    _ = shared;
}
```

Key/signature/ciphertext byte lengths are comptime constants on each
parameter set (`PublicKey.encoded_length`,
`SecretKey.encoded_length`, `ciphertext_length`, `shared_length`). For
serialization use `public_key.toBytes()` / `PublicKey.fromBytes(&bytes)` and
the corresponding secret-key helpers.

## Post-Quantum: ML-DSA (Digital Signatures)

NIST FIPS 204 parameter sets are `MLDSA44`, `MLDSA65`, and `MLDSA87` under
`std.crypto.sign.mldsa` (note lowercase `mldsa`, not `ml_dsa`).

```zig
fn mlDsaExample(io: std.Io) !void {
    const DSA = std.crypto.sign.mldsa.MLDSA65;
    const kp = DSA.KeyPair.generate(io);

    const msg = "message to sign";
    const signature = try kp.sign(msg, null); // null = deterministic
    try signature.verify(msg, kp.public_key);

    // Hedged signing uses caller-provided randomness:
    var noise: [DSA.noise_length]u8 = undefined;
    io.random(&noise);
    const hedged = try kp.sign(msg, noise);
    try hedged.verify(msg, kp.public_key);
}
```

The `noise` argument is `?[noise_length]u8`: `null` gives deterministic
signatures; non-null gives hedged signatures. `sign` returns
`Signature` (error union for context too long); `verify` returns
`SignatureVerificationError!void`. `signWithContext` / `verifyWithContext`
bind a context string (max 255 bytes).

## Randomness

`std.crypto.random` does **not** exist in 0.16/0.17. Use `io`:

```zig
fn randomExample(io: std.Io, gpa: std.mem.Allocator) !void {
    var buf: [32]u8 = undefined;
    io.random(&buf); // infallible

    var secure: [32]u8 = undefined;
    try io.randomSecure(&secure); // fallible CSPRNG

    _ = buf;
    _ = secure;
    _ = gpa;
}
```

For key generation and nonces, prefer `io.randomSecure` or the library's
`KeyPair.generate(io)`, which fills seeds via `io.random`.

## HTTP Client / TLS

TLS for HTTPS is provided through `std.http.Client` and the system
certificate bundle, not a separate `std.crypto.tls` namespace. `Client`
needs both an allocator and an `Io` value.

```zig
fn httpExample(io: std.Io, gpa: std.mem.Allocator) !void {
    var client: std.http.Client = .{ .allocator = gpa, .io = io };
    defer client.deinit();

    var body_buf: [4096]u8 = undefined;
    var body_writer: std.Io.Writer = .fixed(&body_buf);
    const result = try client.fetch(.{
        .location = .{ .url = "https://example.com/" },
        .method = .GET,
        .response_writer = &body_writer,
    });
    _ = result.status;
    _ = body_writer.buffered();
}
```

`fetch` returns `FetchResult{ .status }` and writes the body to
`response_writer`. `client.request(method, uri, options)` is the lower-level
streaming API and requires the caller to call `request.deinit()`.
