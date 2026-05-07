## "Analyzing React Native Abbott Libre 3 app"  
https://claude.ai/share/f65431ff-2023-4c81-88fb-d13ca977e4d5.

---

## "LibreLinkUp API 5.x Investigation"
https://www.perplexity.ai/computer/a/llu-v5-investigation-report-jgxtdKsOS5.9.aqmVmgzYw?fbclid=IwY2xjawRWpvFleHRuA2FlbQIxMABzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEekNxHZnyCFAo8ncJQ8VZ29bDyfe7pZA7VrTAJBbk_e3wtlhHXaTwVA-Otj6I_aem_T5C-lDh1o2k-2LDz7yz-6Q 

---


## "Libre 3 SKB reverse-engineering plan"

This document is the **research artifact and road map** for the
attempt to port the iOS Libre 3 app's `Libre3SKBCryptoLib` ("Secure
Key Box") into Swift.

**Status as of 2026-05-07: the original goal — a stock, non-jailbroken
iPhone that pairs and reads Libre 3 sensors end-to-end — is on hold.**
The 2026-05-07 Ghidra session confirmed that the SKB uses Chow-style
white-box AES with build-time-embedded keys (~700 KB of T-tables),
which makes the kAuth derivation chain non-portable without months of
specialist white-box-cryptography work. See "2026-05-07 Ghidra session
— white-box AES confirmed" below for the diagnosis.

The shippable subset that survived the verdict is **"Phase 2-prime"
(see Workplan below): a jailbreak-only read-only Swift app** that
captures per-sensor `kEnc`/`ivEnc` once via Frida (when Abbott's app
does the pairing) and then decodes packet traffic on its own. Not the
original goal, but a useful checkpoint.

The rest of this document is preserved as a complete record of what
was learned, so a future session — yours or someone else's — can pick
up either with the read-only path (Phase 2-prime) or, if motivation
returns, with white-box reimplementation (Phase 1.5, deprioritized).

The shape of the work is dictated by what we already know from the
2026-05-03 Frida captures, from Juggluco's Android source, and from a
deep static + dynamic analysis pass through the iOS binary completed
2026-05-04 / 2026-05-05. As of those passes:
- Every protocol method is identified on iOS.
- The device-identity blobs are extracted (with caveats; see "Identity
  blobs" below).
- The challenge crypto is plain AES-CCM-128 with `kAuth` as the key
  (no per-packet KDF — the doc's earlier KDF hypothesis was wrong).
- The kAuth derivation is **gated by an obfuscated algorithm-ID
  registry** in the bundled crypto library; static analysis on iOS
  alone cannot decode the registry IDs.

A 2026-05-05 evening session resolved most of the remaining iOS
function shapes (challenge orchestrator, encrypt primitive, kAuth
derivation worker) and ruled out the static-only path for the kAuth
algorithm. The strategic pivot from that session: **port forward by
disassembling the Android `liblibre3extension.so` instead** — it is
the same code as the iOS Libre3SKBCryptoLib, but Android binaries
typically ship with thinner obfuscation than iOS App Store binaries.

## Strategic context

**The Libre 3 / 3+ crypto is effectively frozen for the product
lifetime.** Abbott also ships a small dedicated hardware reader for
the Libre 3, and that reader has no internet connection — meaning it
cannot receive an OTA crypto update. Whatever protocol the reader
ships with, the sensors must continue to honor for the entire
3 / 3+ generation. Libre 4 will likely break the protocol, but
3 / 3+ won't change underneath us.

That changes the cost-benefit of the RE work:

- **One disciplined Ghidra pass beats incremental porting.** Every
  byte we extract — kAuth derivation, metcrc, the cert wrapping, etc.
  — is a durable artifact. There's no "ship something now and come
  back when Abbott rotates keys" pressure. The work doesn't expire.
- **Two Swift code paths to support, but no protocol divergence
  between them.** We want both fresh-activation and take-over (NFC of
  an already-active sensor). They share the entire BLE handshake; the
  only difference is the NFC second-command prefix (`02 A0 7A` vs
  `02 A8 7A`), and even those share the same `metcrc(time, accountId)`
  generator. So the RE scope for both is the same; only the iOS UX
  differs.
- **Take-over still uses fresh-path BLE crypto.** Cached `kAuth` is
  per-device-per-sensor. When a user takes over a sensor that another
  phone activated, our app has no cached `kAuth` — so it runs the
  full fresh-path challenge. The kAuth derivation
  (`FUN_10000b0a8` on iOS, opcode 6 on Juggluco) therefore sits on
  the critical path even for the "minimal" take-over MVP. There is
  no shortcut path that lets us defer it.

**Strategy:** finish the Ghidra pass on Android `liblibre3extension.so`
to resolve the registry algorithm IDs that iOS static analysis
cannot decode. Then port wholesale. See "Workplan / Phase 1.5" below.

## Tooling at our disposal

For the remaining RE work:

- **Ghidra 12** — primary static-analysis platform.
  - iOS project already loaded with the Libre3 mach-O, demangler run,
    ivar names recovered. Useful as a cross-reference for Android
    findings.
  - Phase 1.5 needs a **second project** loading the Android
    `liblibre3extension.so` (arm64-v8a). Same instruction set as iOS
    arm64; symbols may be more complete on Android.
- **Frida 17** — dynamic instrumentation on the jailbroken test
  phone. Working hooks exist for FSOpenSSL methods, RAND_bytes, and
  ECPrime256KeyPair. Useful for capturing test vectors for any new
  function we want to validate.
- **objection** — REPL-style frontend to Frida. Useful for ad-hoc
  exploration: dumping ivar values, calling methods directly, listing
  loaded classes/selectors without writing a Frida script. Good for
  pinning down behavior of suspect functions before scripting them.
- **An Android device or emulator** (optional but useful for
  Phase 1.5 validation) — Frida supports Android too; running
  `liblibre3extension.so` under instrumentation gives us a second
  way to dump algorithm-ID dispatches, complementing static analysis.

Plan-B tooling, only if Android RE also hits a wall:

- **The hardware reader firmware.** Likely runs the same SKB logic in
  cleaner (un-obfuscated) form on a smaller MCU. Extraction is harder
  than IPA decryption (no jailbreak shortcut), but the firmware would
  give us an independent reference implementation to compare against.
  Bookmark, don't pursue unless blocked.

## Status (as of 2026-05-05 night pass)

- 🔑 **Keystone discovery: the bundled crypto is WhiteCryption Secure
  Key Box (SKB).** The Android APK ships
  `lib/arm64-v8a/libSecureKeyBoxJava.so` exporting the public
  `Java_com_whitecryption_skb_*` JNI surface, and the iOS binary
  contains the matching error strings (`"SKB failed on line="`,
  `"wrapDBKey: Error initializing SKB Engine, error %d"`,
  `Libre3SKBCryptoLib`). The 32-bit "opaque algorithm IDs" are
  WhiteCryption per-build identifiers passed as the `alg`/`sub`/`mode`
  arguments to `Engine.createCipher` / `createTransform` /
  `createKeyAgreement` and to `SecureData.derive` / `export`. The
  165-byte `app_private_key` blob is `Engine.createDataFromExported`
  input; the 149-byte `exportKAuth` output is `SecureData.export`.
  See "WhiteCryption SKB" section below — this reframes the entire
  Phase 1.5 plan: we are matching call sequences against a known API
  contract, not decoding opaque IDs from scratch.


- ✅ **iOS reverse engineering complete at the structural level.**
  Three SKB classes (`Libre3SKBCryptoLib`, `Libre3BCSecurityContext`,
  `CGMSensor`) fully mapped: ivar layouts, method addresses, protocol
  surface. Every challenge-flow function decompiled and labelled.
- ✅ **Challenge crypto algorithm pinned.** It is plain
  **AES-CCM-128 with `kAuth` as the key, `nonce1` as the AES-CCM
  nonce, tag_len=4, no KDF in front.** Same primitive both directions
  (encrypt and decrypt); the patch supplies a fresh nonce for the
  decrypt direction. The earlier "KDF over `kAuth ‖ nonce1`"
  hypothesis was disproven during the evening pass.
- ✅ **Identity blob structure mapped (raw scalars unverified).**
  `app_private_key`, `app_certificate`, and `patchSigningKey` are
  dumped for both security versions, but the 32 B at offset `+0x61`
  of the `app_private_key` blob are likely **wrapped/encrypted** —
  Juggluco ships *different* bytes at that offset for the same v0
  certificate, which means the bare scalar isn't there in plaintext.
  The wrapping format is unknown; see "Identity blobs" below.
- ✅ **Curve mix discovered.** App ECDH uses **P-256**. Patch signing
  uses **P-192 (secp192r1)**. CryptoKit doesn't support P-192 — the
  Swift port must use `Security.framework` for `setPatchCertificate`.
- ✅ **Wire protocol pinned from Juggluco.** Outbound chunking
  (`[offsetLE16][≤18B]`), inbound notification reassembly
  (`[seq][payload]`), first-notification framing (`[signal][len]`),
  signal bytes (4/8/10/15), and the full command sequence are now
  documented; see "Wire protocol details" below.
- ✅ **SKB API contract pinned from Juggluco.** Two JNI entry points
  (`process1` int-returning, `process2` bytes-returning) with opcodes
  1–9 cover the entire protocol surface. Reference test vectors are
  pinned in `libre3init.java`. See "SKB JNI contract from Juggluco"
  below.
- ✅ **Reusable Swift code identified in DiaBLE.** AES-CCM packet
  encrypt/decrypt, P-256 ephemeral generation, packet descriptor table,
  BLE UUIDs, and security command constants are already implemented in
  `DiaBLE/DiaBLE/{Crypto,Libre3}.swift` and can be reused / cherry-picked.
- 🚫 **Static-only iOS RE has hit its limit.** The kAuth derivation
  (`FUN_10000b0a8`) runs through the **WhiteCryption SKB algorithm-ID
  registry** — primitives are looked up by per-build 32-bit IDs
  (`0x31d921aa`, `0x67b3ac1`, `0x26e5fe85`, `0x62065f69`, …) that
  identify WhiteCryption Engine entries (cipher/transform/key-agreement)
  rather than standard primitives directly. We resolve them by
  matching call sequences in the Android sibling against the public
  WhiteCryption Engine API. See "Bundled crypto registry" section.
- 🎯 **Phase 1.5 in progress.** Android libraries staged at
  `research/android/arm64-v8a/`:
  - `liblibre3extension.so` (3.9 MB) — Abbott glue + statically linked
    WhiteCryption SKB engine; same code as iOS Libre3SKBCryptoLib.
    Exports only `JNI_OnLoad`; `process1`/`process2` are bound via
    `RegisterNatives` at load time. **Packing status TBD** (has
    unstripped C++ symbols which suggests at least partially
    plaintext, but unconfirmed).
  - `libcrl_dp.so` (711 KB) — NFC `metcrc` lib; exports `JNI_OnLoad`
    only; binds `DPGetActivationCommandData` (and three siblings:
    `ABT_LIB_NFC_Activation`, `ABT_LIB_NFC_ActivationComplete`,
    `ABT_LIB_GetSensorActivationTime`) via `RegisterNatives`.
    **Confirmed packed**: `.text` AND `.rodata` are encrypted at
    rest. Bytes don't disassemble in Ghidra; entropy uniformly
    high. Bootstrap unpacker at `entry()` → `FUN_00102e1c` →
    indirect call (probably constructs decrypted entry point).
    Static analysis blocked until either (a) the unpacker is
    reverse-engineered and applied offline, or (b) decrypted
    memory is dumped from a running Android process via Frida.
  - `libSecureKeyBoxJava.so` (2.8 MB) — **the public WhiteCryption
    JNI surface; not linked by Libre 3 itself but invaluable as the
    reference implementation of the same Engine dispatcher**. 32 JNI
    methods: Engine / Cipher / Transform / KeyAgreement / SecureData
    / SkbException. Decompiling these gives us the exact shape every
    algorithm-ID call has to land on. **Packing status TBD** — must
    be verified before counting on it as a reference. If unpacked,
    becomes the keystone Phase 1.5 artifact.
  - Other peripheral libs: `libscp.so`, `libcp_lc.so` (license check),
    `libcrl_alarms.so`, `librealm-jni.so`, etc. — out of scope for
    the BLE handshake.
- 🚫 **WhiteCryption code-pack discovered on Android.** At least
  `libcrl_dp.so` ships with `.text` and `.rodata` encrypted. The 16
  JNI table entries (recovered structurally — see
  `ghidra/RecoverJniRegisterNatives.java`) point at addresses that
  Ghidra refuses to disassemble. The 24 KB JNI table at `0x198010`
  is structurally intact (relocations applied) but every name/sig/fn
  pointer lands in encrypted memory. Only the bootstrap stub at
  `entry`/`FUN_00102e1c` is plaintext. iOS does NOT have this layer
  (it relies on FairPlay, which we stripped at IPA decryption time —
  iOS Libre3 binary functions decompile cleanly).
- ✅ **`libSecureKeyBoxJava.so` is fully plaintext** (verified
  2026-05-06). `Java_com_whitecryption_skb_Engine_createCipher` at
  `0x176a4` decompiles cleanly: log strings (`"Creating cipher..."`),
  switch on validated `alg`, dispatch to internal cipher constructor
  `FUN_0014912c(engineCtx, alg, sub, mode, params, ivOrKey, &out)`.
  Algorithm IDs in this library's switch (`0xac25893`, `0x2f6f7d34`,
  `0x61c347a8`, …) are different from the Libre 3 customer build's
  IDs because per-build ID randomization is part of WhiteCryption's
  protection — but the dispatcher *logic* is identical across builds,
  which is enough for call-shape matching. New SKB error magic
  observed: `0x7bdf8f7d` (thrown on null params; analogue of iOS
  `0x79d7cd5b`-success / `0x6fe311b4`-no-impl). **This library now
  becomes the keystone Phase 1.5 reference.**
- 🎯 **New Phase 1.5 attack plan:** decompile each public
  WhiteCryption Engine JNI handler in `libSecureKeyBoxJava.so`
  (createDataFromExported, createKeyAgreement, computeSecret,
  createCipher (done), Cipher.processBuffer/Final, SecureData.derive,
  SecureData.export, plus the internal dispatcher `FUN_0014912c`).
  Pin each handler's argument layout. Then return to the iOS Libre
  3 binary and identify SKB-internal call sites by call-shape
  pattern matching, not by ID lookup. Combine with the existing iOS
  Frida tracer (after dropping the hooks that trip anti-tamper) to
  capture the runtime `params`/`iv` byte blobs at the boundaries
  between iOS Libre 3 code and its embedded SKB engine. This makes
  the unpacked Android `liblibre3extension.so` no longer a hard
  dependency — useful as a tiebreaker if call-shape matching is
  ambiguous, but not blocking.
- ⏸ **Swift port still paused.** The encrypt/decrypt + cert validation
  + ephemeral generation parts are now portable today (see "What's
  portable now without Phase 1.5"). The kAuth derivation port still
  blocks fresh-pairing end-to-end, so we wait.

## 2026-05-07 Frida polling pass — durable findings

A series of Frida sessions against the official iOS app on the
jailbroken phone, observing the registry-context globals via **pure
memory polling** (no `Interceptor.attach`, no `Stalker`, no hooks of
any kind — `setInterval` reading globals every 250 ms). This sidesteps
anti-tamper entirely. Six findings, ordered by strategic impact:

1. **`g_otherKey` is the plaintext 65-B uncompressed P-256 patch
   static pubkey.** First 65 bytes of `g_otherKey` body decode as
   the textbook `04 ‖ X(32) ‖ Y(32)`:
   - X = `e1165ff1b5176eab31b93e5625424b4d3a58bff3987142570aab5c8f513a37aa`
   - Y = `36f34078ed15a2bcf7afebe0dfb31fa5013a0683ab4a7c21628ab8158c85748a`

   Three captures (different processes, ASLR slides, pairings) returned
   **bit-for-bit identical** bytes. Either a per-product-line constant
   or per-sensor-stable. Capture once on a *different* sensor before
   pinning as a constant. Either way: portable to Swift today.

2. **`g_appPrivKey` body encoding is deterministic and build-time
   fixed.** Three captures returned bit-for-bit identical body bytes
   `0x10..0xff` — values all in 0..7 range, suggesting 3-bit-per-digit
   encoding (windowed-NAF / signed-digit scalar recoding, or a
   virtualized-VM bytecode stream). The transform is purely a function
   of the 165-B wrapped blob, not of device/sensor/process state. **One
   Ghidra pass on `libSecureKeyBoxJava.so`'s `createDataFromExported`
   gives the unwrap recipe forever.**

3. **`g_kAuthOut` decoded structurally — 16-byte AES key in a
   SecureData of a different subtype than the EC private.** Header:
   ```
   +0x00  vtable = 0x1017c2488   ← DIFFERENT from g_appPrivKey's 0x1017c2610
   +0x08  impl   = 0x0
   +0x10  ptr to inner buffer (heap)
   +0x18  count  = 1
   +0x20  length = 0x10            ← 16 bytes (AES-128 key)
   +0x28  ptr to inner buffer (heap)
   +0x30  length = 0x10            ← 16 bytes (again)
   ```
   Two `length=16` markers confirm kAuth is an AES-128 key as expected.
   The distinct vtable suggests a "raw symmetric key" SecureData
   subtype vs the "EC private scalar" subtype used for `g_appPrivKey`.

4. **The plaintext 16 bytes of kAuth are NOT capturable by polling.**
   Following pointer slots inside the kAuth handle: targets at +0x10
   and +0x28 are heap addresses that `Process.findRangeByAddress`
   reports as **already unmapped** by the time we read them. Memory at
   +0x40 was observed being recycled across deep polls into:
   - `icudt70l.dat` mapping pointers,
   - C++ doubles (`0x3ff0000000000000` = 1.0,
     `0x3fe7777777777777` ≈ 0.733),
   - ASCII bytes that decode to `"\x16TrustRevocationChecked"`.

   The SecureData buffer holding the 16-B plaintext is freed shortly
   after kAuth is consumed (presumably immediately after
   `challengeDecrypt` extracts session `kEnc`/`ivEnc` into the AES-CCM
   context). The transient lives < 1 s. Polling cannot catch it.

5. **Anti-tamper tolerance is sharply state-dependent.** Empirical
   ladder, in order of bar-height:

   | Mode | Idle/cached state | Fresh-pairing handshake |
   |---|---|---|
   | Pure poller (0 Interceptor, 0 Stalker) | ✅ survives | ✅ survives |
   | 4 outer-Swift Interceptor hooks | ✅ survives, captured `initECDH` ×2 | ❌ crash on NFC |
   | 11 outer-Swift Interceptor hooks | ❌ crash at T&C accept | n/a |
   | `Stalker.follow` + `addCallProbe` on registry helpers | n/a | ❌ crash after NFC |

   Even Stalker is detected during fresh-pairing crypto, despite no
   `.text` patches. The check appears to read thread-state / PC ranges
   that Stalker's JIT-recompiled blocks change. **Pure polling is the
   only Frida mode that survives a real handshake on this binary.**

6. **Cached-pairing path is more permissive.** Re-attach to an
   already-paired app where kAuth is restored from disk: 4 outer hooks
   survive cleanly. The harder tripwire fires specifically during the
   live `deriveKAuthFromPatchEphemeral` workload, not at the outer
   wrappers themselves.

### Strategic conclusions

- **Frida-as-spy ceiling reached.** Everything observable without
  hooks has been observed. Everything else needs hooks, and hooks
  during fresh-pairing trip anti-tamper regardless of approach. The
  only remaining Frida value is capturing `kEnc`/`ivEnc` from
  `CGMSensor` ivars post-handshake (plaintext per the doc) for
  validating packet AES-CCM in Swift — useful but not load-bearing.

- **The path to kAuth derivation is exclusively static RE now.** kAuth
  is fully white-boxed end-to-end (the plaintext exists for < 1 s, and
  hooks that could observe it crash the handshake). The deterministic
  SecureData encoding makes Ghidra on `libSecureKeyBoxJava.so` the
  high-leverage move: one pass gives the unwrap forever.

- **One more layer flipped from "blocked" to "portable today":** the
  patch static P-256 pubkey. See "What's portable to Swift right now"
  below for the updated portability table.

## 2026-05-07 Ghidra session — white-box AES confirmed; Phase 1.5 deprioritized

A focused Ghidra pass on the iOS Libre3 binary, following the lead from
the Frida polling findings above. The pass produced two strategic
results: a complete picture of the engine-init / unwrap call chain, and
**conclusive evidence that the SKB encrypted state is Chow-style
white-box AES**. The latter is the reason Phase 1.5 is now deprioritized
(see "Strategic verdict" below).

### Engine-init / unwrap call chain (verified)

The keystone was `FUN_100007f08` — the Realm DB-key unwrap function
(error strings `"wrapDBKey: ..."`). It's small (0x1cc bytes), plain C++,
and exposes the entire SKB API surface in canonical order:

```
FUN_100007e9c              PRNG / availability check (returns 0xc on OK)
FUN_100aa9f08              Engine.createInstance (singleton; refcounted)
FUN_100aaa4a8              Engine.createDataFromExported (4-arg)
FUN_1000080d4              AES-CCM processCipher (alg=0x17b8051a)
FUN_100aaa864              registry_dispose (already pinned in doc)
FUN_100aaa2e0              Engine.destroyInstance
```

Engine init constants (in __DATA):

| Address | Size | Role |
|---|---|---|
| `DAT_100fc9418` | **0x92c** (2348 B) | Engine config blob — passed wholesale to `FUN_100bc9964` (engine constructor). Internal structure looks like a serialized state machine, NOT raw key bytes. |
| `DAT_100fc93f0` | 16 B | Build diversification GUID: `0c 8f 93 ee 7d 11 b6 e7 b8 8c 32 04 be 07 45 0a`. Used as identifier in engine init's conditional branch. Matches the ASCII-hex string we saw in runtime registry context at +0xc8 — three independent confirmations of the same value. |
| `DAT_100fc9d44` | 16 B | **All zeros.** Unconditionally `_memcpy`-ed into engine state offset +0x114. Default placeholder, not key material. |

Engine singleton state (in __DATA, runtime-populated):

| Address | Role |
|---|---|
| `DAT_1019df168` | Engine mutex (lock/unlock via `FUN_100a210f8`/`FUN_100a21128`) |
| `DAT_1019df170` | Singleton engine pointer; refcount at `+0x4a*4 = +0x128` |
| `DAT_101f6db20` | Real impl-list-array (the `0x100ba0b0c` referenced in the existing doc is just a getter thunk for this address) |

### `createDataFromExported` dispatcher (`FUN_100aaa4a8`) — confirmed registry walker

```c
long * FUN_100aaa4a8(long ctx, long blob, undefined8 blob_len, long &out_handle) {
    if (out_handle == 0 || blob == 0 || ctx == 0 || ctx != DAT_1019df170)
        return 0xa844e8f;                    // INVALID_ARG
    plVar5 = 0x6fe311b4;                     // NO_IMPL_FOUND default
    impls = FUN_100ba0b0c();                 // get impl array
    for (i = 0; i < impl_count; i++) {
        impl = impls[i];
        rc = (*(impl->vtable + 0x50))(impl, blob, blob_len, &out_handle);
        if (rc != 0x6fe311b4) return rc;     // SUCCESS or hard error
    }
    return 0x6fe311b4;
}
```

**New role offset: `+0x50` for `createDataFromExported`.** Adds to the
doc's existing role-offset table:

| Build | Offset | Role |
|---|---|---|
| Android `libSecureKeyBoxJava.so` | `+0x78` | createCipher |
| iOS Libre 3 customer | `+0x68` | createCipher |
| iOS Libre 3 customer | **`+0x50`** | **createDataFromExported** ← new |

The iOS function `0x100aaab88` (5-arg, calls `vtable[+0x18]` directly,
not registry-walking) is **NOT** `createDataFromExported` after all.
It's still TBD — likely `createDataFromWrapped` or `wrapDataFromPlain`
based on the 5-arg shape. The doc's earlier `registry_import_key`
labelling of `0x100aaab88` is now superseded.

### Wrapped-blob format — fully decoded with second test vector

We now have **two** wrapped 165-byte blobs that share the WhiteCryption
exported-SecureData wrapper format:

1. `app_private_key[v0]` — known from earlier extraction.
2. **DB encryption key blob at `0x100e69e22`** — newly captured this
   session. Bytes:
   ```
   b3 b2 86 4c 02 00 00 00 00 00 00 00 20 00 00 00
   00 96 95 77 4b 9a 04 53 51 fb 16 0b ec 5f 49 db
   df 57 45 48 50 67 78 6c de 13 08 83 d8 3d f6 96
   81 e8 88 84 bc 7a 48 7a 64 46 35 f7 49 ba 3e b7
   04 00 00 00 01 18 49 c5 ad 66 35 9c 98 e7 09 07
   02 f4 4b ca 75 33 51 3a 19 92 ac d0 b7 00 00 00
   20 a1 38 e1 52 00 dd bc bb 09 65 53 9e 83 d2 06
   7a 64 bd 64 ce ee 6f d0 e2 5e ed d7 58 2e 3e 9a
   18 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
   00 f2 56 f9 dc e4 83 e6 ae f3 d9 20 bb 34 33 58
   99 c4 31 dc 5f
   ```

Confirmed format (`165 B = 0xa5`):

| Offset | Field | Notes |
|---|---|---|
| `+0x00` | 4 B per-blob cookie | random per-blob |
| `+0x04` | 12 B header | format version + flags + payload-length hint |
| `+0x10` | 33 B shared marker | **identical across all blobs from this engine** — likely the WhiteCryption `export_guid` baked into the engine |
| `+0x31` | 16 B per-blob IV | likely AES-CBC IV |
| `+0x41` | 4 B count = 1 (BE) | number of records that follow |
| `+0x45` | 24 B record header | per-record metadata (algorithm tag + reserved) |
| `+0x5d` | 4 B length = 32 (BE) | size of payload |
| `+0x61` | 32 B ciphertext | likely AES-CBC, 2 blocks, key embedded in white-box tables |
| `+0x81` | 16 B zero padding | last CBC block? terminator? |
| `+0x91` | 20 B HMAC trailer | likely HMAC-SHA-1 over bytes 0..0x91 |

Both blobs follow this format identically. Same wrapper algorithm
unwraps both. **The unwrap algorithm itself, however, is white-boxed
(see below) — there's no bare AES key to extract.**

### White-box AES table decoders — the strategic blocker

`FUN_100b675cc` (called once at engine-init) is a guarded one-shot that
calls `FUN_100b66ff8` and `FUN_100b6709c`. Both decode large compressed
data tables into runtime buffers:

| Decoder | Input | Output buffer | Output size |
|---|---|---|---|
| `FUN_100b66ff8` | `DAT_1012162e8` (LFSR-XOR'ed bitstream) | `DAT_10192f168` | **0x20000 = 128 KB** |
| `FUN_100b6709c` | `DAT_1012362e8` (0x512f6 B compressed via `FUN_100a34af8`) | `DAT_10194f168` | **0x90000 = 576 KB**, XOR-masked with running checksum |

**Total decoded table data: ~700 KB.** That size and the structure of
the decoders (XOR-masked, LFSR-deobfuscated, indexed at runtime) are the
unmistakable signature of **Chow-style white-box AES with embedded
key**:

- Chow-1 white-box AES is ~770 KB of T-tables (12 rounds × 16 cells × ~4 KB).
- The XOR-masking is the standard "external encoding" applied to
  WBAES tables to hide the round structure.
- The diversification GUID at `DAT_100fc93f0` is used to "diversify"
  these tables per build — meaning every iOS install of this version
  has the *same* tables (matching the deterministic-encoding
  observation from three independent Frida captures), but a different
  build (e.g., a future Libre 4) gets fresh tables.

**There is no bare AES key in this binary.** The key was consumed by
the table-generation step that ran on the WhiteCryption build server,
and what ships is the lookup tables themselves. To reuse this
"key" from Swift, one would have to:

1. Extract ~700 KB of compressed tables from the binary.
2. Reimplement `FUN_100b66ff8` + `FUN_100b6709c` in Swift.
3. Reimplement the table-indexed AES round function that consumes the
   runtime tables.
4. Reimplement the `createDataFromExported` wrapper format parser on
   top of (3).
5. Repeat for every other crypto primitive that's also white-boxed —
   the ECDH multiply (kAuth derivation step 4), the KDF chain (steps
   5–6), the challenge AES-CCM (separate worker at `0x10000b280`).

Total scope: a from-scratch port of the WhiteCryption SKB engine.
Specialist white-box-cryptography work, weeks-to-months range. Academic
attacks against Chow-style WBAES exist (BGE2004, Lepoint et al. 2013)
but require non-trivial cryptanalysis to apply and yield only the round
keys, not necessarily a usable AES-128 key.

### Strategic verdict

The Frida path topped out at "what's observable without hooks during a
real handshake." The Ghidra path topped out at "the cryptographic
primitives are white-boxed and the engine state machine is encoded
inside ~700 KB of T-tables." Both paths produce useful artifacts but
neither produces a portable kAuth derivation in a reasonable time
budget.

**Phase 1.5 (full SKB unwrap → Swift port) is therefore deprioritized.**
This is not an "abandon" — every byte we extracted (patch static pubkey,
deterministic SecureData encoding, wrapper format, engine-init chain,
WBAES table sizes) remains durable knowledge. If white-box-cryptography
expertise becomes available later, the artifacts above are the entry
point.

What remains shippable today (without Phase 1.5):

| Component | Status | How |
|---|---|---|
| `setPatchCertificate` (P-192 ECDSA verify) | ✅ Portable | `Security.framework` |
| Patch static P-256 pubkey extraction | ✅ Portable | Plaintext slice of cert bytes 0x21..0x61 (per-sensor) or pin as constant if confirmed product-line-fixed |
| `generateAppEphemeralPublicKey` | ✅ Portable | CryptoKit |
| `packetEncrypt`/`packetDecrypt` | ✅ Portable | DiaBLE drop-in (CryptoSwift CCM) |
| Read-only sensor decryption with Frida-extracted `kEnc`/`ivEnc` | ✅ Achievable per-sensor | One-shot Frida capture during/after Abbott's app does the pairing; Swift app then reads packets only |
| Fully autonomous fresh-pairing in Swift | ❌ Blocked | Requires full white-box reimplementation; out of scope per this session's verdict |

### If ever revisited

Concrete entry points for a future session that wants to take the
white-box-reimplementation route:

1. Decompile `FUN_100bc9964` (the engine constructor that consumes the
   0x92c config blob). Confirms whether the config blob is a state
   machine for the WBAES tables or has independent structure.
2. Walk the impl-list-array at `DAT_101f6db20` after engine init via
   Frida polling. Each impl pointer's `vtable[+0x50]` is a candidate
   `createDataFromExported` handler — though if these are stubs
   handing off to interpreted bytecode, that confirms the WBAES
   verdict triple-fold.
3. Dump the ~700 KB tables from `DAT_10192f168` and `DAT_10194f168`
   post-engine-init via Frida polling (these are runtime buffers, not
   in the binary). Compare across iOS installs to confirm
   deterministic table content.
4. Apply Lepoint et al. 2013 BGE-improvement attacks to recover the
   AES round keys from extracted tables. This is a research project
   in itself.

If a future session wants the read-only Swift app instead, the entry
point is much simpler — see "Phase 2-prime" added below.

## Loading context for a fresh session

**A new session starting from here should read in this order:**

### Tier 1 — start here for Phase 1.5

1. **This document, "Status" + "WhiteCryption SKB" + "Workplan / Phase 1.5"** —
   the current plan, the framework identification, and what's
   actively being worked on.
2. **"SKB JNI contract from Juggluco"** (above) — the API surface
   any RE work must respect. Two entry points (`process1`/`process2`),
   nine opcodes, with reference test vectors.
3. **"WhiteCryption SKB"** (above) — the framework. Engine API
   contract, evidence on both platforms, and the iOS algorithm IDs
   with their best-guess WhiteCryption Engine entry mappings.
4. **`research/android/arm64-v8a/libSecureKeyBoxJava.so`** — the
   public WhiteCryption JNI reference. **Decompile this first** to
   learn the Engine dispatcher's argument shapes before tackling
   Libre 3's private SKB instance.
5. **`research/android/arm64-v8a/liblibre3extension.so`** — Abbott's
   private SKB engine + opcode handlers. The main Ghidra target.
6. **`research/android/arm64-v8a/libcrl_dp.so`** — the NFC `metcrc`
   lib. Smallest target; do this first to validate the workflow.
7. **Juggluco entry points (read these to understand the exact
   contract you're matching):**
   - `Juggluco/Common/src/libre3/java/tk/glucodata/ECDHCrypto.java`
     (calls opcodes 1, 2, 4)
   - `Juggluco/Common/src/libre3/java/tk/glucodata/libre3init.java`
     (the integration test — opcodes 1–9 in sequence with reference
     bytes; lines 40–61)
   - `Juggluco/Common/src/libre3/java/tk/glucodata/Libre3GattCallback.java`
     (the BLE state machine; opcodes 5–9)
   - `Juggluco/Common/src/main/cpp/libre3/loadlibs.cpp`
     (the JNI-shim/dlopen layer that confirms class name & signatures)

### Tier 2 — iOS-side reference (cross-validate Android findings against these)

8. **The iOS Libre 3 binary** — `Payload/Libre3.app/Libre3` from the
   decrypted IPA. ~24 MB ARM64 mach-O. Same SKB code as Android,
   useful for sanity-checking that an Android function matches its
   iOS counterpart.
9. **This document, sections "Binary map" and "Identity blobs"** —
   exact iOS file offsets, ivar layouts, and globals (`0x1019df3xx`
   block).
10. **`../Libre3_RE_handoff.md`** (project root) — full project
    history, every prior Frida capture's findings.

### Tier 3 — Swift port reference (for Phase 2, when we get there)

11. **`libre3BTsampleApp/libre3BTsampleApp/Libre3ResearchMaterial.swift`**
    — captured constants and handshake transcripts.
12. **`libre3BTsampleApp/libre3BTsampleApp/Libre3SecurityProtocol.swift`**
    — the Swift contract. Each method maps 1:1 to a Juggluco opcode.
13. **`libre3BTsampleApp/libre3BTsampleApp/Libre3TestVectors.swift`**
    — pinning tests; new SKB methods get their own tests added here.
14. **DiaBLE Swift reference** —
    `DiaBLE/DiaBLE/{Crypto,Libre3}.swift` (external reference).
    Working Swift for AES-CCM packets, P-256 ephemerals, packet
    descriptor table, BLE UUIDs.
15. **Juggluco AES-CCM session crypto** —
    `Juggluco/Common/src/main/cpp/bcrypt/bcrypt.cpp` — reference
    for `packetEncrypt`/`packetDecrypt` byte-format.

### Tier 4 — Frida captures (when raw byte sequences are needed)

16. **`../frida/libre3-transfer-20260503-224622.log`** — full BLE
    handshake transcript with glucose/status/history.
17. **`../frida/libre3-transfer-20260503-231350.log`** — symbol dump
    confirming the iOS binary is Swift-name-stripped.
18. **`../frida/libre3-transfer-20260505-185133.log`** + the
    follow-up at 17:21 — Phase 1.5 tracer baseline. The first run
    crashed the app (SKB-internal hooks tripped invariant checks);
    the second confirmed the protocol-layer hooks attach cleanly and
    captured `exportKAuth` firing twice during state probing. Use
    these logs as cautionary tales for tracer scope.

The current sample app builds and passes nine self-tests covering the
non-SKB layer. Anything new added in this RE work plugs into the
`Libre3SecurityKeyBox` protocol and validates by extending
`Libre3TestVectors`.

## What we're targeting

The contract is in [`Libre3SecurityProtocol.swift`](libre3BTsampleApp/libre3BTsampleApp/Libre3SecurityProtocol.swift).
A correct implementation must satisfy these methods:

| Operation                              | Notes                                                                |
|----------------------------------------|----------------------------------------------------------------------|
| `generateNFCActivationPayload(time, accountId)` | 10-byte `metcrc` after `02 A0 7A` (activation) or `02 A8 7A` (transfer). |
| `resetCryptoContext()`                 | Per-connection state reset.                                          |
| `initECDH(appPrivateKey, kAuth?)`      | Loads app private key blob and optionally cached `kAuth`.            |
| `setPatchCertificate(_)`               | Validates the 140-byte patch cert (sensor→app; ECDSA-P192, signing key already known). NB: distinct from the 162-byte *app* cert that the app sends.|
| `generateAppEphemeralPublicKey()`      | Returns 65-byte uncompressed P-256 (the SKB also keeps the private). |
| `setPatchEphemeralPublicKey(_)`        | Stores the 65-byte patch ephemeral pub for later derivation.         |
| `deriveKAuthFromPatchEphemeral(_)`     | Fresh path: derives `kAuth` from app priv + patch static + patch eph.|
| `challengeEncrypt(nonce1, plaintext)`  | 36-byte input `r1(16) ‖ r2(16) ‖ blePIN(4)` → 40-byte ciphertext.    |
| `challengeDecrypt(nonce, ciphertext)`  | 60-byte input → 56-byte output `r2(16) ‖ r1(16) ‖ kEnc(16) ‖ ivEnc(8)`. App MUST verify the returned r2 and r1 match what it sent. |
| `exportKAuth()`                        | Reads `CGMSensor.exportedkAuth`, returns 149-byte Data (per Juggluco). |
| `packetEncrypt(plaintext, descriptor)` | Per-packet AES-CCM with `tag_len = 4`. Output: `ct(N) ‖ tag(4) ‖ seqLE16(2)` = N+6 bytes. |
| `packetDecrypt(ciphertext, descriptor)`| Per-packet AES-CCM. Trailing 2 bytes are seqLE16 reused as nonce[0..1]. |

## Wire protocol details (cross-referenced from Juggluco)

The SKB only handles the cryptographic primitives. The bytes wrapping
each call come from the BLE state machine. Source: Juggluco's
`Libre3GattCallback.java` (state machine + chunking) and `bcrypt.cpp`
(session AES-CCM). Pinning these here so the Swift port doesn't need
to re-derive them from raw captures.

### BLE chunking (outbound large writes)

Cert / app-ephemeral / challenge bytes are written in 20-byte chunks:

```
chunk[0..1]  = offset, little-endian uint16
chunk[2..19] = up to 18 bytes of payload
```

- 162-byte app certificate → 9 chunks (8 × 18 + 1 × 18).
- 65-byte app ephemeral pubkey → 4 chunks (3 × 18 + 1 × 11).
- 40-byte challenge ciphertext → 3 chunks (2 × 18 + 1 × 4).

### Notification reassembly (inbound large reads)

Multi-packet notifications on the cert and challenge characteristics
have one byte of sequence framing:

```
notif[0]   = sequence number (1, 2, 3, …)
notif[1..] = payload fragment
```

The first command/response notification announces the burst length:

```
cmdresp[0] = signal byte
cmdresp[1] = expected total length of upcoming reassembled payload
```

Signal bytes observed by Juggluco:

| Signal | Meaning                          | Triggers           |
|--------|----------------------------------|--------------------|
| `4`    | CertificateAccepted (length-1 notif, no body to follow) | App sends command `9` |
| `8`    | ChallengeLoadDone (67-B challenge follows) | App reads challenge characteristic |
| `10`   | CertificateReady (140-B patch cert follows) | App reads cert characteristic |
| `15`   | EphemeralReady (65-B patch ephemeral follows) | App reads cert characteristic |

### Same characteristic, three payload kinds (cert characteristic)

The cert characteristic carries three different payload sizes, each
with a different SKB destination:

| Length | Direction | What it is                    | SKB call                |
|--------|-----------|-------------------------------|-------------------------|
| 162 B  | app→sensor | app certificate (baked-in)   | (none — wire payload)   |
| 140 B  | sensor→app | patch certificate            | `setPatchCertificate`   |
| 65 B   | app→sensor | app ephemeral pubkey         | (output of `generateAppEphemeralPublicKey`) |
| 65 B   | sensor→app | patch ephemeral pubkey       | `setPatchEphemeralPublicKey` then `deriveKAuthFromPatchEphemeral` |

### Full security-command sequence

Fresh-pairing path (no cached `kAuth`):

```
01 → write to command/response
02 → after write-ack of 01
[chunk 162-B app cert to cert characteristic]
03 → after final cert-write-ack
[notif: signal 10, len 140] → reassemble 140-B patch cert
setPatchCertificate(rdtData)
0D → after setPatchCertificate
[chunk 65-B app ephemeral pubkey to cert characteristic]
03 → after final ephemeral-write-ack (commandphase < 5)
[notif: signal 15, len 65] → reassemble 65-B patch ephemeral
deriveKAuthFromPatchEphemeral(patchEph)
17 → after derive
[notif: signal 8 OR direct: 23 B] → r1(16) ‖ nonce1(7)
generate fresh r2(16); plaintext = r1 ‖ r2 ‖ blePIN(4) (36 B)
encrypted = challengeEncrypt(nonce1, plaintext)   ← 40 B output
[chunk 40-B encrypted to challenge characteristic]
08 → after final challenge-write-ack
[notif: signal 8, len 67] → reassemble 67-B (60 B ct + 7 B nonce)
plain = challengeDecrypt(nonce, ct[0..60])         ← 56 B output
verify r2/r1 match what was sent
extract kEnc = plain[32..48], ivEnc = plain[48..56]
exportKAuth() → 149-B blob, persist as cached kAuth
init AES-CCM session with kEnc / ivEnc
enable patch control notifications (start of normal traffic)
```

Cached-pairing path (when `exportedkAuth` is non-empty):

```
initECDH(kAuth, level=1) → loads cached state, sets isPreAuthorized=true
17 → write to command/response
[challenge 23/67 flow as above; ECDH/cert exchange skipped]
```

### Outgoing patch-control quirk

`outCryptoSequence` starts at **1** (not 0) and increments per outgoing
encrypt. The first outgoing encrypted command therefore uses
`nonce[0..1] = 0x0001`. Confirmed in `bcrypt.cpp:79-92`.

### kAuth persistence size

The Juggluco-cached `kAuth` blob is **149 bytes**. Anything significantly
different from that on the iOS side suggests the wrapping format
differs. Worth checking once `exportKAuth` is reached.

## SKB JNI contract from Juggluco

Juggluco does NOT implement the SKB themselves — they `dlopen`
Abbott's `liblibre3extension.so` and call into it via two JNI
entry points. This is the **authoritative API surface**: anything
the SKB needs to do for the Libre 3 protocol routes through these
two functions.

Source: `Juggluco/Common/src/main/cpp/libre3/loadlibs.cpp` and
`Juggluco/Common/src/libre3/java/tk/glucodata/{ECDHCrypto,libre3init,Libre3GattCallback}.java`.

### The two JNI entry points

Registered against the Android class
`com/adc/trident/app/frameworks/mobileservices/libre3/security/Libre3SKBCryptoLib`:

```c
jint   process1(JNIEnv *env, jclass cl, jint op, jbyteArray a, jbyteArray b);
jbyteArray process2(JNIEnv *env, jclass cl, jint op, jbyteArray a, jbyteArray b);
```

Same class name on iOS — the iOS `Libre3.Libre3SKBCryptoLib` is
the same code, just compiled to ARM64 Mach-O. (Confirmed: Juggluco's
test integration calls `loadECDHCrypto` which dlopens
`liblibre3extension.so`, never implementing the crypto in C++.)

### Opcode mapping

| Op | Function called via | Inputs | Output | Maps to our protocol |
|----|---------------------|--------|--------|----------------------|
| 1  | `process1` | `null, null` | int (status) | `resetCryptoContext` |
| 2  | `process1` | `appPrivKeyBlob, kAuthBlob?` | int | `initECDH(appPrivateKey, kAuth?)` — second arg is `null` for fresh, cached `kAuth` blob (149 B per Juggluco) for take-over |
| 4  | `process1` | `patchCert (140 B)`, `null` | int (1=ok) | `setPatchCertificate` |
| 5  | `process2` | `null, null` | bytes (65 B) | `generateAppEphemeralPublicKey` |
| 6  | `process1` | `patchEphemeral (65 B)`, `null` | int (1=ok) | `setPatchEphemeralPublicKey` + `deriveKAuthFromPatchEphemeral` (combined into one call!) |
| 7  | `process2` | `nonce1 (7 B)`, `plaintext (36 B)` | bytes (40 B) | `challengeEncrypt` |
| 8  | `process2` | `nonce (7 B)`, `ct+tag (60 B)` | bytes (56 B) | `challengeDecrypt` |
| 9  | `process2` | `null, null` | bytes (149 B per Juggluco) | `exportKAuth` |

Note that op 6 combines `setPatchEphemeralPublicKey` and
`deriveKAuthFromPatchEphemeral` into a single call — on iOS these
appear separated in the Swift API but the underlying SKB exposes
just one operation.

### Reference test vectors (from `libre3init.java:45-61`)

A complete pinned handshake transcript for v1 (the real-sensor path
of the Juggluco integration test). These are golden inputs/outputs:

| Stage | Bytes (hex) | Length |
|-------|-------------|--------|
| `rdtData` (patch cert in) | `01 51 41 08 93 4C ...` | 140 B |
| `data6` (patch ephemeral in) | `04 F3 9D 2D F9 DA B5 78 CA C7 2B AA E2 7F F1 EC 27 18 34 35 91 19 8B 52 10 70 25 98 A5 28 65 C3 1E F4 65 9B 57 6C C2 FB B5 41 6D 06 77 5E D6 5E 04 A9 BF 0F 3E 9D 45 73 8A E4 85 60 49 81 2A 81 1B` | 65 B |
| `nonce1` | `A5 01 00 00 92 D0 44` | 7 B |
| `uit` (challenge encrypt plaintext) | `C6 57 A6 92 E5 7C 63 F2 C9 A1 99 22 BE DD 9E F4 21 24 27 C0 C9 74 EC A3 70 91 77 59 14 F9 BC 3D F4 89 54 99` | 36 B |
| `nonce` (decrypt direction) | `A6 01 00 00 12 C2 C3` | 7 B |
| `bytes60` (challenge decrypt input) | `4A F5 6F A6 46 70 F9 0D ...` (60 B in source) | 60 B |

The `AuthKey` returned by op 9 (kAuth) is the goal: any port that
gets the same kAuth from feeding these inputs through opcodes 1–6
is correct.

### NFC activation lib (`libcrl_dp.so`)

A separate Android `.so` provides the NFC `metcrc` generator:

```c
jint DPGetActivationCommandData(JNIEnv*, jclass, jbyteArray out, jlong time, jlong account);
```

Maps to our `generateNFCActivationPayload(time, accountId)`. Same
extraction story as `liblibre3extension.so` — pull from a Libre 3
Android APK, `arm64-v8a` flavor.

## WhiteCryption SKB (the algorithm-ID layer, identified)

The bundled crypto library inside `Libre3SKBCryptoLib` (both iOS and
Android) is **WhiteCryption Secure Key Box** (formerly Intertrust
WhiteCryption; product line "white-box cryptography"). It is
registry-style: primitives are looked up by per-build 32-bit
identifiers, dispatched via vtables, and operate on opaque key
handles. This is what blocks pure static analysis — but knowing the
framework dramatically narrows the search.

### Evidence

- Android APK ships `lib/arm64-v8a/libSecureKeyBoxJava.so` exporting
  the public WhiteCryption JNI surface verbatim:
  `Java_com_whitecryption_skb_{Engine,Cipher,Transform,KeyAgreement,
  SecureData,SkbException,...}_*` (32 methods). This `.so` is **not**
  loaded by the Libre 3 process itself (Libre 3's own
  `liblibre3extension.so` statically links its own private SKB engine
  with different keys), but it's an exact decompilable reference for
  the Engine dispatcher's argument shapes.
- iOS Libre 3 binary contains the matching SKB error strings:
  `"SKB failed on line="`,
  `"wrapDBKey: Error initializing SKB Engine, error %d"`,
  `Libre3SKBCryptoLib`, `Skb*` — same WhiteCryption error reporting,
  same Engine init pattern.
- Internal symbols seen in `liblibre3extension.so`'s C++:
  `pEngine`, `pKeyRoot`, `SecureFileStream`, `invCheck`, `invCount`,
  `flagged`, `cryptLog` — standard WhiteCryption SKB engine internals
  plus anti-tamper integrity counters. iOS almost certainly carries
  the same anti-tamper layer.

### Public WhiteCryption Engine API (the contract every algorithm-ID call lands on)

From `libSecureKeyBoxJava.so`'s exports — all calls funnel through
this small set:

| WhiteCryption JNI | What it does | Maps to Libre 3 step |
|---|---|---|
| `Engine.createDataFromExported(blob, exportKey?)` | unwrap a previously exported `SecureData` blob into a live handle | `initECDH` loading the 165-B `app_private_key`; `exportKAuth`-cached path reloading 149-B kAuth |
| `Engine.createDataFromWrapped(blob, ...)` | unwrap a wrapped blob (different format than exported) | possibly the `patchEphemeral`/`patchStatic` ingestion |
| `Engine.wrapDataFromPlain(plain, ...)` | wrap raw plaintext into a `SecureData` handle | not directly used in handshake; appears in DB-key path |
| `Engine.generateSecureData(alg, params, ...)` | generate fresh secret material (e.g. ephemeral private key) | `generateAppEphemeralPublicKey` (and the underlying private it keeps) |
| `Engine.createCipher(alg, sub, mode, params, ...)` | construct a cipher object | `challengeEncrypt`/`challengeDecrypt` (AES-CCM-128) and `packetEncrypt`/`Decrypt` |
| `Engine.createTransform(alg, sub, ..., params, ...)` | construct a hash/MAC/PRF/KDF object | inside kAuth derivation (the KDF/expand step) |
| `Engine.createKeyAgreement(alg, sub, ..., params, ...)` | construct an ECDH object bound to a private SecureData | `deriveKAuthFromPatchEphemeral` step 1 — bind app private |
| `KeyAgreement.computeSecret(otherPubBytes)` | run ECDH, return shared `SecureData` | `deriveKAuthFromPatchEphemeral` step 4 — one or two ECDH ops |
| `KeyAgreement.getPublicKey()` | get our pubkey bytes | the inverse during ephemeral generation |
| `SecureData.derive(alg, params, otherSecure?, otherPub?, info, ...)` | KDF/HKDF/SP-800-56C derive a child `SecureData` | `deriveKAuthFromPatchEphemeral` step 5/6 — KDF expand → kAuth |
| `SecureData.export(exportKey?)` | serialize a `SecureData` handle into a portable wrapped blob | `exportKAuth` — produces the 149-B blob persisted as cached kAuth |
| `SecureData.wrap(...)` / `getPublicKey` / `getInfo` | accessors / wrappers | as needed |
| `Cipher.processAad / processBuffer / processFinal` | streaming encrypt/decrypt | inside the AES-CCM workers |
| `Transform.addBytes / addSecureData / getOutput / finalize` | streaming hash/MAC | inside KDF chain |
| `Engine.setExportKey(...)` / `isExportKeySet` / `setDeviceId(...)` | bind the per-instance "root" wrapping key (typically derived from device-bound material) | iOS-side equivalent runs once, before `initECDH`. The 32 B at `+0x61` of `app_private_key` are wrapped under this export-key root, which is why Juggluco's bytes differ from Abbott's at the same offset. |
| `Engine.getRandomBytes(...)` | SKB-internal RNG | `generateNonce` calls path through here |
| `Engine.getInfo(...)` | get build/version info | introspection only |
| `SkbException.getErrorCodeEnum(...)` | error-enum bridge | error reporting |

### How this maps to the iOS algorithm IDs

The IDs we observed (`0x31d921aa`, `0x67b3ac1`, …) are the **per-build
identifiers WhiteCryption emits** when the customer's SKB build is
compiled — they encode `(family, sub, mode, parameter)` tuples and
are baked into both the customer's calling code (Libre 3) **and** the
SKB engine's own dispatcher. They are identical across iOS and
Android because both ship the same WhiteCryption build. They are
**not** standard OIDs and cannot be looked up against a public table.

To resolve them, we don't need to crack the ID hash — we need to
match the **call sequence shape** against the WhiteCryption Engine
API above:

- An `Engine.createDataFromExported`-style call has a distinctive
  signature: takes a `(blob_ptr, blob_len, export_key_handle, &out)`
  tuple, returns a `SecureData` handle. Step 1 of kAuth derivation
  matches this exactly (input: 165-B `app_private_key`).
- A `KeyAgreement.computeSecret`-style call takes a `(self_handle,
  other_pubkey_ptr, len, &shared_handle)` tuple. Step 4 matches
  (input: 65-B patch ephemeral).
- A `SecureData.derive`-style call takes a `(self_handle, alg_id,
  params_blob, other_secure_handle?, other_pub_ptr?, info_ptr,
  info_len, &out_handle)` tuple. Steps 5/6 match.
- A `SecureData.export` call takes `(self_handle, export_key, &out_buf,
  &out_len)`. Returns the 149-B blob. `exportKAuth` matches.

So the Phase 1.5 attack is: **decompile each opcode handler in
`liblibre3extension.so`'s `process1`/`process2`, identify which
WhiteCryption Engine call each step performs by argument shape, then
record (per-build-id → Engine entry) for each.**

### Status codes (function returns)

iOS Libre 3 customer build:

| Magic | Meaning |
|-------|---------|
| `0x79d7cd5b` | success |
| `0xa844e8f`  | null / generic error |
| `0x6fe311b4` | "no implementation found" (registry walked, none accepted) |
| `0xfffffffe` | per-call failure |

Standalone Android `libSecureKeyBoxJava.so` build (different magic
numbers because each customer build randomizes the codes; same
*roles* though — usable as cross-build anchors during call-shape
matching):

| Magic | Meaning |
|-------|---------|
| `0x285a20d0` | success (caller stores `impl` ptr at `out_handle + 0x08`) |
| `0x7bdf8f7d` | INVALID_ARG / null pointer / wrong engine |
| `0x72ab2bb5` | NO_IMPL_FOUND (try the next impl in the registry list) |

These show up everywhere as `if (status == <success_magic>)` checks
— useful as anchors in fresh decompiles.

### Registry helper functions (iOS file offsets)

| Address | Function | Calling convention |
|---------|----------|---------------------|
| `0x100aaa6d0` | `registry_get_alg(ctx, alg, sub, mode, params, ivOrKey, &out)` | walks impl list, calls `vtable[0x68]` on each |
| `0x100aaa7b0` | `registry_get_alg_3arg(ctx, alg, params, &out)` | walks impl list, calls `vtable[…]` |
| `0x100aaab88` | `registry_import_key(ctx, buf, len, comp_len, &handle)` | imports key material |
| `0x100aaaa40` | `registry_op(handle, op, params, &out)` | runs operation, calls `vtable[0x28]` |
| `0x100aaab2c` | `registry_run(impl)` | calls `vtable[0x10]` (used by AES-CCM) |
| `0x100aaa864` | `registry_dispose(handle)` | calls `vtable[0]`, `operator delete` |
| `0x100ba0b04` | impl-list-count | |
| `0x100ba0b0c` | impl-list-array | |

### Confirmed dispatcher shape (from `libSecureKeyBoxJava.so` `FUN_0014912c`)

Every WhiteCryption Engine-side dispatcher has this exact form:

```c
int dispatch(engineCtx, alg, sub, mode, params, ivOrKey, &out_handle) {
    if (any arg null || engineCtx != GLOBAL_ENGINE)
        return INVALID_ARG;
    status = NO_IMPL_FOUND;
    for (impl in implList) {
        rc = (*(impl->vtable + ROLE_OFFSET))(impl, alg, sub, mode,
                                              params, ivOrKey, &out_handle);
        if (rc == NO_IMPL_FOUND) continue;
        if (rc == SUCCESS) {
            out_handle->impl = impl;   // bookkeeping, +0x08 in handle struct
            return SUCCESS;
        }
        return rc;  // a real error from the impl
    }
    return NO_IMPL_FOUND;
}
```

`ROLE_OFFSET` differs per build:

| Build | Offset | Role |
|---|---|---|
| Android `libSecureKeyBoxJava.so` | `+0x78` | `vtable.create` (createCipher etc.) |
| iOS Libre 3 customer | `+0x68` | same role (per build the slot moved) |

Each `WCHandle` (Cipher / SecureData / KeyAgreement / Transform) is:
```
struct WCHandle {
    void *vtable;   // +0x00
    void *impl;     // +0x08  — populated by dispatcher on SUCCESS
    /* per-handle state */
};
```

This shape is the call-pattern anchor we use to identify WhiteCryption
Engine-side dispatcher call sites in the iOS Libre 3 binary, regardless
of the per-build randomized algorithm IDs.

### Engine API surface — confirmed dispatcher signatures (verified 2026-05-06 against `libSecureKeyBoxJava.so`)

Each entry maps a public WhiteCryption Engine method to its internal
dispatcher. The dispatcher is the function we pattern-match on iOS to
identify call sites.

| Engine method | Internal dispatcher (Android offset) | Signature | iOS analogue |
|---|---|---|---|
| `Engine.createCipher` / `createTransform` | `FUN_0014912c` | `(engineCtx, alg, sub, mode, params, ivOrKey, &out)` | `0x100aaa6d0` (calls `vtable[0x68]`) |
| `Engine.createKeyAgreement` | `FUN_00149234` | `(engineCtx, alg, params, &out)` | TBD — iOS may have a separate 4-arg dispatcher distinct from the SecureData-side one |
| `Engine.createDataFromExported` | `FUN_00148edc` | `(engineCtx, blob_ptr, blob_len, &out)` | re-examine `0x100aaab88` (was guessed as 5-arg; Android shows 4-arg) |
| `KeyAgreement.computeSecret` | `FUN_001497a8` | `(self_handle, peerPub, peerLen, flags, &out)` | TBD |
| `SecureData.derive` | `FUN_00149504` | `(self_handle, alg, params, &out)` | likely `0x100aaa7b0` (the 4-arg dispatcher we already pinned, same signature shape) |
| `SecureData.export` | TBD (Android offset not yet decompiled) | TBD | TBD |
| `Engine.generateSecureData` | TBD | TBD | TBD |

### `SecureData.derive` algorithm topology (from Android, 19 cases)

Each case marshals a different Java params object into a stack-allocated
struct that's passed as `params`. The struct layout is the input-topology
fingerprint for that algorithm — and matching the iOS-side struct
construction against this table is how we identify which standard primitive
each iOS algorithm-ID corresponds to without ever decoding the IDs themselves.

| Android ID (this build) | Param struct shape | Likely standard primitive |
|---|---|---|
| `(no params)` | `params == NULL` | trivial transform — slice/identity |
| `0x701a194e` | `{1× int}` | output-size-only (truncated hash, MGF) |
| `0x74c0204b` | `{2× int}` | offset+length slice |
| `0x500f1633`, `0x8cb35db`, `0x38d75457`, `0x3d691ddc`, `0x5070ece6`, `0x51d17e30` | `{byte[], byte[], 3× int}` | HKDF / X9.63 KDF / single-step (salt + info + sizes) |
| `0x644cae5b` | `{SecureData, byte[], 2× len}` | mixed-input KDF (HKDF-Extract with secure salt) |
| `0x215db43d` | `{2× byte[], extra}` | HKDF-style with two arrays |
| `0x11ca8606` | `{4× int, byte[], SecureData, 2× flag}` | counter-mode KDF or PBKDF2 |
| `0x28a768c2` | `{3× SecureData, 3× byte[], sizes}` | NIST SP 800-56C two-step (Extract+Expand) — strongest kAuth-step candidate |
| `0x112a770a` | `{byte[], byte[], 2× int}` | Extract-only (HKDF-Extract) |

The Libre 3 customer-build IDs `0x26e5fe85` (kAuth step 5) and `0x62065f69`
(kAuth step 6) match two rows of this table. To resolve which two, we open
the iOS kAuth derivation worker (`FUN_10000b0a8`) and look at the params
struct it builds at each of the two `dispatch_derive4` call sites — the
struct's field layout will match exactly one row above.

### Anti-tamper escape hatch — Stalker, not Interceptor

The 2026-05-05 Frida crash happened because `Interceptor.attach` patches the
hooked function's prologue, and the WhiteCryption `invCheck`/`invCount`
counters validate `.text` bytes. Solution: **switch to Frida's Stalker** for
hooks inside SKB-internal code paths (`0x10000b0a8` kAuth worker,
`0x10000b280` AES-CCM worker, `0x100aaa*` registry helpers). Stalker observes
execution by emitting events without patching the underlying instructions —
transparent to bytewise integrity checks. Performance is worse but it doesn't
matter for the small set of calls we care about.

### `createDataFromExported` (verified 2026-05-06)

Outer JNI wrapper at `Java_com_whitecryption_skb_Engine_createDataFromExported`
is a thin 3-arg JNI marshaller that:

1. Pins the input `byte[]` blob via `GetByteArrayElements`.
2. Fetches the singleton engine context via `FUN_0011cff0`.
3. Calls the inner dispatcher
   `FUN_00148edc(engineCtx, blob_ptr, blob_len, &out_handle)`.
4. Throws if the returned status is not the success magic.
5. Wraps the resulting native handle in a Java `SecureData` object.
6. Releases the pinned blob with `JNI_ABORT`.

Two consequences:

- **The inner dispatcher signature is 4-arg `(ctx, buf, len, &out)`**, not 5-arg
  as the iOS doc previously guessed for the `registry_import_key` family.
  The iOS function `0x100aaab88` should be re-examined with this in mind —
  the apparent "comp_len" arg may have been a mis-read or it may be a per-
  build flag that's always 0 for this entry.
- **The export key is implicit** — `createDataFromExported` takes no
  export-key argument, only the blob. The engine reads its stored
  export-key state (set previously via `Engine.setExportKey`/`setDeviceId`)
  to unwrap. **This confirms that the Libre 3 customer build wraps
  `app_private_key` under per-instance/per-customer state, and that
  static Swift reimplementation of the unwrap is not feasible without
  recovering that state.**

The accepted workaround (already pre-stated in Phase 2 step 7): extract
the unwrapped private scalar at runtime via Frida, pin as a per-version
constant in `Libre3ResearchMaterial.swift`. Durable as long as Abbott
doesn't rotate the embedded private key — which is essentially the same
as their inability to rotate the entire SKB build, since the export-key
root was baked in at compile time.

### Globals around `0x1019df3xx` (the registry context block)

| Address | Holds | Confirmed contents (2026-05-07) |
|---------|-------|----------------------------------|
| `0x1019df3e0` | last status code | `0x79d7cd5b` (SUCCESS) observed post-`initECDH` |
| `0x1019df3e8` | registry context | heap pointer, populated post-`initECDH` |
| `0x1019df3f0` | `app_private_key` SecureData handle | vtable `0x1017c2610`. Body is **deterministic VM bytecode** (256 B, values in 0..7), **not** a plaintext scalar. Bit-identical across captures. |
| `0x1019df3f8` | `kAuth` SecureData handle | vtable `0x1017c2488` (different subtype from EC-private). Wraps a 16-B AES-128 key. Two `length=16` markers in header. **Plaintext bytes freed within ~1 s of derivation** — not capturable by polling. |
| `0x1019df400` | **patch static P-256 pubkey, plaintext** | 65 B uncompressed `04 ‖ X(32) ‖ Y(32)` at offset 0..0x40 of the body. Bit-identical across 3 captures (likely product-line constant, pending one cross-sensor confirmation). |
| `0x1019df408` | temp ctx, freed after use | observed `0x0` post-handshake |

**Captured patch static P-256 pubkey (2026-05-07):**

```
X = e1165ff1b5176eab31b93e5625424b4d3a58bff3987142570aab5c8f513a37aa
Y = 36f34078ed15a2bcf7afebe0dfb31fa5013a0683ab4a7c21628ab8158c85748a
```

If confirmed product-line-fixed by capturing on a different sensor,
pin as `Libre3ResearchMaterial.patchStaticPublicKey` and use directly
in Swift; no per-handshake extraction needed. If per-sensor-stable
instead, extract from the validated cert (after `setPatchCertificate`)
and cache.

### Algorithm IDs we observed (now with WhiteCryption-Engine guesses)

These are the WhiteCryption per-build identifiers seen on iOS. The
"Engine entry" column is the public-API call this argument shape best
matches; "primitive" is the standard primitive that entry would
configure. All to be confirmed by Android decompilation.

| ID | Where used | Engine entry (likely) | Primitive (likely) |
|----|------------|----------------------|--------------------|
| `0x31d921aa` | step 1 of kAuth derivation | `Engine.createDataFromExported` (`alg` arg) | unwrap app private SecureData |
| `0x1428c92e` | sub-param of `0x31d921aa` | export-key/curve binding | P-256 binding for the unwrapped EC private |
| `0x67b3ac1`  | step 4 of kAuth derivation | `Engine.createKeyAgreement` + `KeyAgreement.computeSecret` | ECDH (P-256) once or twice |
| `0x26e5fe85` | step 5 of kAuth derivation | `SecureData.derive` (`alg` arg) | KDF expand — HKDF-SHA256 or NIST SP 800-56C step |
| `0x62065f69` | step 6 of kAuth derivation | `SecureData.derive` again | KDF finalize → `kAuth` SecureData |
| `0x2f320ad5` | challenge AES-CCM worker | `Engine.createCipher` (`alg` arg) | AES family |
| `0x17b8051a` | challenge AES-CCM worker | sub/mode arg | AES-128 / CCM |

The keystone Phase 1.5 deliverable is filling the right two columns
with confirmed bindings. Once that's done we know exactly which
standard primitives to invoke from Swift (CryptoKit/Security.framework
where supported, CryptoSwift for CCM).

## What's portable to Swift right now (without Phase 1.5)

Even before kAuth derivation is decoded, several protocol pieces are
already portable byte-for-byte:

| Component | Status | How |
|-----------|--------|-----|
| `setPatchCertificate` (P-192 ECDSA verify) | ✅ Portable | `Security.framework` (`SecKeyVerifySignature` + `kSecAttrKeyTypeECSECPrimeRandom`, 192 bits). `patchSigningKey[v]` extracted; signed range = cert bytes `0..0x61`; signature = bytes `0x61..0x91` (48 B raw r‖s, DER-wrap before passing). |
| **Patch static P-256 pubkey** | ✅ Portable | **Captured plaintext from `g_otherKey` (2026-05-07).** Pin as constant if confirmed product-line-fixed; otherwise extract from cert post-validation. See "Globals around `0x1019df3xx`" for X/Y bytes. |
| `generateAppEphemeralPublicKey` | ✅ Portable | CryptoKit `P256.KeyAgreement.PrivateKey()` → `.x963Representation` (65 B uncompressed). |
| `packetEncrypt` / `packetDecrypt` | ✅ Portable | Drop in from DiaBLE `Crypto.swift` (CryptoSwift `CCM(tagLength: 4)`). Nonce assembly `seq(2) ‖ desc(3) ‖ ivEnc(8)`. |
| `challengeEncrypt` (the math) | ⚠️ Algorithm-portable, key-blocked | Plain AES-CCM-128, key=kAuth, nonce=nonce1, tag_len=4. CryptoSwift handles it. **Needs kAuth from Phase 1.5 before it can be tested end-to-end.** |
| `challengeDecrypt` (the math) | ⚠️ Same | Same primitive, patch-supplied 7-B nonce. |
| `deriveKAuthFromPatchEphemeral` | ❌ Blocked | The whole Phase 1.5 target. **Confirmed 2026-05-07: kAuth is fully white-boxed, plaintext lives < 1 s, runtime extraction infeasible.** Static RE on `libSecureKeyBoxJava.so` is the only path. |
| `generateNFCActivationPayload` | ❌ Blocked | `metcrc` not yet decoded — Phase 1.5 also tackles this via `libcrl_dp.so`. |
| `exportKAuth` | ⚠️ Format-blocked | We know it's a 149-B blob (per Juggluco). The wrapping format is unknown; will fall out of Phase 1.5. |

Concretely, **the encrypt/decrypt/cert-verify code can be written and
unit-tested today against captured byte vectors** — we just can't run
it against a live sensor until kAuth is reachable.

## Reusable Swift code from DiaBLE

The DiaBLE project (external reference checkout)
already implements parts of the Libre 3 stack in Swift. We should
cherry-pick rather than rewrite:

| What                                | Where                                      | Status   |
|-------------------------------------|--------------------------------------------|----------|
| AES-CCM `encryptPacket`/`decryptPacket` with correct nonce assembly `seq(2) ‖ desc(3) ‖ ivEnc(8)` | `DiaBLE/Crypto.swift:37-70` | drop-in (uses CryptoSwift's `CCM(tagLength: 4)`) |
| P-256 ephemeral keypair via CryptoKit (`P256.KeyAgreement.PrivateKey()` + `.x963Representation`) | `DiaBLE/Crypto.swift:14-21` | drop-in for `generateAppEphemeralPublicKey()` |
| BCSecurityContext (kEnc/ivEnc/seq holder) | `DiaBLE/Libre3.swift` (search `BCSecurityContext`) | reference; matches our 36-byte ivar layout |
| Packet descriptor table (8 × 3-byte rows) | `DiaBLE/Libre3.swift` (search `packetDescriptors`) | identical to `bcrypt.cpp:32-40` and our `Libre3TestVectors.packetDescriptorTable` |
| BLE service / characteristic UUIDs  | `DiaBLE/Libre3.swift` (search `Libre3.UUID`) | drop-in |
| Security command/event byte constants | `DiaBLE/Libre3.swift` (`Libre3SecurityConstants`) | reference |

Caveats when porting from DiaBLE:

- DiaBLE's `deriveSymmetricKey()` uses HKDF-SHA256 with empty salt /
  empty info as a placeholder — this is **not** how the iOS SKB
  derives session keys (the SKB extracts `kEnc`/`ivEnc` directly from
  the decrypted challenge response). Don't port the HKDF path.
- DiaBLE's `process1`/`process2` Juggluco-shim stubs (around
  `Libre3.swift:1215-1219`) are placeholders that throw — they
  don't implement the SKB. We supply the implementation.
- DiaBLE depends on **CryptoSwift** for AES-CCM (CryptoKit lacks CCM;
  CommonCrypto only does GCM). The sample-app `Package.swift` /
  Xcode project must add the CryptoSwift SPM dependency before
  porting `Crypto.swift`.

## Architecture

The SKB is split across **three Swift classes** in the iOS app, plus
the FSOpenSSL ObjC wrapper around a bundled OpenSSL/BoringSSL fork:

```
┌───────────────────────────────────────────────────┐
│ Libre3.CGMSensor   (orchestrator)                 │
│   ─ holds full handshake state (r1/r2/nonce1/...) │
│   ─ implements Libre3SecurityProtocol             │
│   ┌─────────────────────────────────────────────┐ │
│   │ cryptoLib: Libre3SKBCryptoLib               │ │ ← static identity
│   └─────────────────────────────────────────────┘ │
│   ┌─────────────────────────────────────────────┐ │
│   │ securityContext: Libre3BCSecurityContext    │ │ ← per-packet AES-CCM
│   └─────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────┘
                        │
                        │ on success → fires
                        ▼
┌───────────────────────────────────────────────────┐
│ MSLibre3AuthorizationCompleteEvent (wrappedkAuth) │
└───────────────────────────────────────────────────┘

FSOpenSSL (ObjC class, bundled OpenSSL wrapper)
  ─ provides AES-CCM, ECDSA verify, RAND_bytes, ECDH
  ─ NOT directly called by SKB protocol (CGMSensor calls
    plain-C workers which then call FSOpenSSL primitives)

ECPrime256KeyPair (ObjC class, P-256 key wrapper)
  ─ EC_KEY * lives at ivar +0x08
  ─ used to generate app ephemeral keypair
```

Key facts:

1. **FSOpenSSL bundles its own crypto library**, not CommonCrypto/CryptoKit.
   The bundled lib is a kitchen-sink (LibTomCrypt-style) with all of
   AES, SHA-2, BLAKE2, Blowfish, CAST, RC2, Keccak, and EC math.
2. **`Libre3SKBCryptoLib` and `CGMSensor` have zero `@objc` methods.**
   All their methods are pure Swift, devirtualized (no vtable), called
   by direct `bl <addr>` instructions. They appear in static XREFs.
3. **`+computeECDHSharedAES128:…` is heavily CFF-obfuscated** (state
   cookie `0xE657AD74`, jump table at `0x100e6a8fc`). Other FSOpenSSL
   methods are plain code.
4. **`Libre3SKBCryptoLib` and `CGMSensor` are NOT obfuscated.** Just
   Swift name-stripped.
5. **The whole binary uses iOS 14+ `objc_msgSend$<sel>` stubs in
   `__objc_stubs`**, but FSOpenSSL selectors live on `__objc_selrefs`
   pages `0x101886000`/`0x10188b000` rather than the stub-covered
   `0x101881000–0x101885000` range. That's why our initial XREF hunt
   missed the call sites.

## Class layouts

### `Libre3.Libre3SKBCryptoLib` (identity, 64 bytes)

Class metadata at `0x1018e6788`. Class descriptor at `0x1015f1bc4`.
Field descriptor at `0x1016ad8f4`. Inherits `_SwiftObject`.

| Offset | Field | Type | Notes |
|---|---|---|---|
| `+0x10` | `PUBLIC_KEY_TYPE_UNCOMPRESSED` | Int8/UInt8 (let) | hardcoded `4` (OpenSSL `POINT_CONVERSION_UNCOMPRESSED`) |
| `+0x18` | `patchSigningKey` | NSData? | the 65-byte uncompressed P-192 pubkey |
| `+0x20` | `securityVersion` | UInt | 0 or 1 |
| `+0x28` | `max_key_index` | UInt | from `DAT_10192d4c8 + 0x10` |
| `+0x30` | `app_private_key` | Data | 165-byte serialized blob (see below) |
| `+0x38` | `app_certificate` | Data | 162-byte certificate |

### `Libre3.Libre3BCSecurityContext` (per-packet AES-CCM)

Class descriptor at `0x1015ee0a4`. Field descriptor at `0x1016aa454`.

| Offset | Field | Type | Notes |
|---|---|---|---|
| `+0x10` | `packetDescriptorArray` | Array | matches `Libre3TestVectors.packetDescriptorTable` |
| `+0x18` | `k_enc` | Data | 16-byte AES key |
| `+0x20` | `iv_enc` | Data | 8-byte IV base |
| `+0x28` | `nonce` | Data | 7-byte session nonce |
| `+0x30` | `outCryptoSequence` | UInt32 | outgoing packet counter |

### `Libre3.CGMSensor` (orchestrator, 192 bytes, inherits NSObject)

Class metadata at `0x1018986a0`. Class descriptor at `0x1015f3128`.
Field descriptor at `0x1016ae984`. ObjC method list at `0x100e50730`
(only `init` + `.cxx_destruct` exposed via ObjC). ObjC ivar list at
`0x101833cb0`.

| Offset | Field | Type | Notes |
|---|---|---|---|
| `+0x08` | `sensor` | (BLE sensor reference) | |
| `+0x30` | `deviceType` | | |
| `+0x38` | `cryptoLib` | `Libre3SKBCryptoLib` | static identity |
| `+0x60` | `securityContext` | protocol existential (16 B) | per-packet AES-CCM |
| `+0x70` | `patchEphemeral` | Data | 65-byte patch ephemeral pubkey |
| `+0x78` | `r1` | Data (16 B) | challenge random — captured `5EA50AA5E79C4807D1C5BE386F5E66C6` |
| `+0x80` | `r2` | Data (16 B) | challenge random (not yet captured) |
| `+0x88` | `nonce1` | Data (7 B) | challenge nonce — captured `D70400008CE0AA` |
| `+0x90` | `kEnc` | Data (16 B) | session key — captured `08D1BE34B6BBB6488A2B136B0E161BE5` |
| `+0x98` | `ivEnc` | Data (8 B) | session IV — captured `00000000 9849F0AF` |
| `+0xA0` | `exportedkAuth` | Data | the persistable kAuth blob |
| `+0xA8` | `securityLibInitialized` | Bool | |
| `+0xA9` | `isPreAuthorized` | Bool | |
| `+0xB0` | `initParam` | `libre3SensorInitParam` | persistence |
| `+0xB8` | `securityVersion` | UInt | |

## Binary map (file offsets, all relative to `__TEXT` base `0x100000000`)

### Bundled OpenSSL/BoringSSL functions

| File offset | Function |
|---|---|
| `0x1000067d8` | CRC32 worker (referenced from `metcrc`) |
| `0x100b64130` | MD5 |
| `0x100b64564`, `0x100a21e44` | SHA-256 |
| `0x100b647dc` | SHA-512 |
| `0x100a21750`, `0x100a21a40`, `0x100b64ec8`, `0x100cd21bc` | BLAKE2 |
| `0x100c15c3c`, `0x100c1543c` | AES round (encrypt) |
| `0x100c15f78` | AES round (decrypt) |
| `0x100c159fc` | AES key schedule |
| `0x100c25b78` | Blowfish |
| `0x100c40c78`, `0x100c410b4` | CAST |
| `0x100cc1980` | RC2 |
| `0x100cd0ad0` | Keccak / SHA-3 |
| `0x100ccd380` | PKCS#1 RSA pad |
| `0x100c69b1c` | `EC_KEY_get0_group` |
| `0x100c69d14` | `EC_KEY_get0_public_key` |
| `0x100c6b288` | `EC_GROUP_get_point_conversion_form` |
| `0x100c6e264` | `EC_POINT_point2oct` |
| `0x100cc00c4` | `RAND_bytes` |
| `0x1001e7e94` | `String(cString:bridge:)` |

### FSOpenSSL methods (impl addresses)

| File offset | Method | Size | Obfuscation |
|---|---|---|---|
| `0x1000117E8` | `+md5FromString:` | 0x118 | plain |
| `0x100011900` | `+sha256FromString:` | 0x12C | plain |
| `0x100011A2C` | `+base64FromString:encodeWithNewlines:` | 0xC24 | suspicious — too big for base64 |
| `0x100012650` | `+verifyECDSA:rawData:rsSignature:` | 0x1FC | plain — does P-192 ECDSA via OpenSSL |
| `0x10001284c` | `+computeECDHSharedAES128:appEphemeralKeys:patchStaticPubOctets:patchEphemeralPubOctets:` | 0x1674 | **CFF-obfuscated** |
| `0x100013ec0` | `FUN_100013ec0` | 0xE84 | **CFF-obfuscated debug helper** (hex-dump utility, NOT crypto) |
| `0x100014d44` | `+generateNonce:` | 0x6C | plain — wraps `RAND_bytes` (`FUN_100cc00c4`) into NSData |
| `0x100014DB0` | `+encryptUsingCcmAES128:key:iv:tag_len:` | 0x158 | plain — wraps `FUN_100011400` |
| `0x100014F08` | `+decryptUsingCcmAES128:key:iv:tag:` | 0x178 | plain — wraps `FUN_10001161C` |

### AES-CCM C-level workers

| File offset | Function | Notes |
|---|---|---|
| `0x100011400` | `aes_ccm_encrypt(pt, ptlen, key, iv, ivlen, ct_out, tag_out, tag_len, aad, aadlen)` | the actual AES-CCM encrypt — 10 args |
| `0x10001161C` | `aes_ccm_decrypt(ct, ctlen, key, iv, ivlen, pt_out, tag_in, tag_len, aad, aadlen)` | symmetric decrypt counterpart |

### `ECPrime256KeyPair` (ObjC class wrapping OpenSSL `EC_KEY *`)

EC_KEY* lives at instance ivar **`+0x08`**.

| File offset | Method | Size | Notes |
|---|---|---|---|
| `0x10001038C` | `init` | 0x73C | ⚠️ Frida hook on entry crashes; use `onLeave` only |
| `0x100010AC8` | `initWithKeypairData:publicKey:` | 0x838 | ⚠️ same |
| `0x100011300` | `getPublicKeyOctets` | 0xCC | calls `EC_KEY_get0_group` → `EC_KEY_get0_public_key` → `EC_POINT_point2oct` |
| `0x1000113CC` | `freeResources` | 0x2C | |
| `0x1000113F8` | `getKeyPointer` | 0x08 | trivial getter — `return self->_keyPair` |

### `Libre3.Libre3SKBCryptoLib` methods

(All pure Swift, devirtualized. Find via XREFs to `Libre3SKBCryptoLib::*`
ivar labels. The class methods are lower-level identity primitives,
called from within `CGMSensor` orchestrator methods.)

### `Libre3.Libre3BCSecurityContext` methods

(Same — find via XREFs to `Libre3BCSecurityContext::*` ivar labels.)
The two big methods on this class are likely the per-packet AES-CCM
helpers, but `CGMSensor`'s versions at `0x1000df034`/`0x1000deb14`
are what the rest of the app actually calls.

### `Libre3.CGMSensor` methods (the protocol surface)

Found by Ghidra script that filters functions touching CGMSensor ivars.
Mapped to the protocol surface as follows:

| File offset | Size | CGMSensor ivars touched | Protocol method |
|---|---|---|---|
| `0x100152db0` | 496 | all 15 | **`init` / `resetCryptoContext()`** — zeros every workspace ivar; allocates `cryptoLib` and `securityContext` |
| `0x100222658` | 424 | cryptoLib, exportedkAuth, securityLibInitialized, securityVersion | **`initECDH(appPrivateKey, kAuth?)`** — allocates fresh `Libre3SKBCryptoLib` with defaults, then delegates to `FUN_1001d9c44` |
| `0x100273800` | 608 | cryptoLib | **`setPatchCertificate(_)`** — calls `skb_validate_patch_certificate` (`0x1001d9f8c`) which calls `+verifyECDSA:` |
| `0x10026a0b8` | 164 | patchEphemeral | event handler for `MSLibre3CertificateReadEvent`; the underlying setter is just `self.patchEphemeral = data` (= **`setPatchEphemeralPublicKey(_)`** in our protocol) |
| `0x1002223fc` | 604 | cryptoLib, patchEphemeral, sensor | **`deriveKAuthFromPatchEphemeral()` wrapper** — reads `patchEphemeral`, calls worker `FUN_10000b0a8`, on success advances `securityState=8` and dispatches `MSLibre3ECDHCompleteEvent`. The actual derivation is in the worker. |
| `0x10000b0a8` | — | — | **kAuth derivation worker** — 6-step registry pipeline. See "Bundled crypto registry" above. Output stored at `DAT_1019df3f8`. |
| `0x1002229b8` | 860 | cryptoLib, nonce1, r1, r2, sensor | **`skb_make_random_blob` (orchestrator, NOT `challengeEncrypt`)** — generates `r2` via `+generateNonce:`, appends `r2` and `blePIN` to `self.r1` (via `FUN_100122e94` Data.append calls) so `self.r1` becomes `r1‖r2‖blePIN` (36 B), then calls `FUN_1001da5d8` to encrypt. Mutates `self.nonce1` slot in place to hold the 40-B ciphertext, copies that to `Libre3BLESensor.wrtData`, kicks BLE chunked write. |
| `0x1001da5d8` | — | — | **`challengeEncrypt` — actual primitive.** Thin wrapper that calls `FUN_1001da7e0(input1, input2, callback=FUN_10000b280)`. Inputs are nonce1 and `self.r1` (= 36-B plaintext). Output: 40 B. The first arg is `inout` — function overwrites `self.nonce1`'s slot with the ciphertext. |
| `0x1001da7e0` | — | — | generic 2-input/1-output dispatcher: unwraps Swift `Data` to `(buf, len)` pairs, calls callback with raw bytes, wraps result back into Swift Data. |
| `0x10000b280` | — | — | **AES-CCM-encrypt worker** for challenge crypto. `out_size = len2 + 4` (AES-CCM tag_len=4). Uses registry alg IDs `0x2f320ad5`/`0x17b8051a`. Key (`kAuth`) read implicitly from registry context — not passed as arg. |
| `0x100221d9c` | **1632** | cryptoLib, exportedkAuth, ivEnc, kEnc, r1, r2, securityContext, sensor | **`challengeDecrypt(nonce, ciphertext)`** — writes both `kEnc` and `ivEnc`. Same AES-CCM primitive as encrypt, key=`kAuth`, patch-supplied nonce. |
| `0x100223134` | 388 | exportedkAuth, isPreAuthorized, sensor | **`exportKAuth()` / authorization completion** |
| `0x100222d40` | 216 | (all) | `.cxx_destruct` |
| `0x1000df034` | 0x41C | (uses `securityContext`'s ivars indirectly) | **`packetEncrypt(plaintext, descriptor)`** — `tag_len = 4` hardcoded |
| `0x1000deb14` | 0x520 | same | **`packetDecrypt(ciphertext, descriptor)`** |
| `0x100221c78` | 292 | nonce1, r1 | **`skb_unpack_challenge23`** — splits 23-B challenge into `r1(16) ‖ nonce1(7)` and stores both into self. Returns `length >= 23`. NOT a KDF (the doc previously hypothesized this; that was wrong). |
| `0x100222f74` | — | — | **`dataToByteArray`** — generic Swift `Data → [UInt8]` copier. NOT crypto. Used by both `skb_make_random_blob` (to produce BLE-write bytes) and `deriveKAuthFromPatchEphemeral` wrapper. |
| `0x100122e94` | — | — | likely **`Data.append`** — mutates target Data with appended bytes. Called by `skb_make_random_blob` to build `r1‖r2‖blePIN`. (Not 100% confirmed; structural inference from call pattern.) |
| `0x100222800` | 440 | cryptoLib, sensor | unconfirmed — possibly BLE certificate-fetch wrapper |
| `0x10002e7c8` | — | — | **Swift `Data` destructor / release helper** (NOT the per-packet IV builder). Reads tagged-pointer flags out of a `Data` value and calls `_swift_release` if needed. Doc previously labelled this `skb_build_packet_iv`; that was wrong. The actual per-packet IV builder is somewhere else (TBD; not load-bearing — DiaBLE's port already has working IV assembly). |
| `0x1001d9c44` | — | — | the SKB-init worker behind `initECDH`. Loads version-keyed identity blobs. |
| `0x1001d9f8c` | — | — | `skb_validate_patch_certificate` — calls `+verifyECDSA:` |
| `0x100222e18` | — | — | metadata accessor for `Libre3.CGMSensor` |
| `0x1001da1c4` | — | — | metadata accessor for `Libre3.Libre3SKBCryptoLib` |
| `0x1000df48c` | — | — | metadata accessor for `Libre3.Libre3BCSecurityContext` |

### Methods still to find

Two protocol methods don't touch `CGMSensor` ivars and so didn't show
up in the ivar-fingerprint script. Find via:

- **`generateAppEphemeralPublicKey()`** — find by XREFs to
  `ECPrime256KeyPair::init` (`0x10001038C`) and `getPublicKeyOctets`
  (`0x100011300`). Probably small; lives on `Libre3SKBCryptoLib` or as
  a free Swift function.
- **`generateNFCActivationPayload(time:accountId:)`** — find by XREFs
  to the CRC32 worker `FUN_1000067d8`. Likely on `Libre3SKBCryptoLib`
  since it uses `app_certificate`/`app_private_key` for the metcrc
  input.

## Identity blobs (extracted from binary's lazy-init globals)

Three lazy-initialized globals hold per-security-version identity:

| Global address | Initialized by | Holds |
|---|---|---|
| `DAT_10192d4c8` | `FUN_1002577dc` | `app_private_key[]` (Swift `[Data]`) |
| `DAT_10192d4d0` | `FUN_100257858` | `app_certificate[]` (Swift `[Data]`) |
| `DAT_10192d4d8` | `FUN_1002578d4` | `patchSigningKey[]` (Swift `[String]` — hex-encoded!) |

Each table has **2 entries**: index 0 is security version 0, index 1
is security version 1. Extracted via Frida memory dump after triggering
`initECDH`.

### `app_private_key` (165 bytes per version, serialized wrapper)

⚠️ **The wrapping format is not yet decoded.** Cross-referencing
with Juggluco's `LIBRE3_APP_PRIVATE_KEYS` array (in `ECDHCrypto.java`)
shows that **Juggluco ships *different* bytes at offset `+0x61`
than iOS, even though both produce the same `app_certificate[v0]`**.
That means at least one of:
- The 32 bytes at `+0x61` are wrapped/encrypted (with a
  per-platform KEK), and the SKB unwraps them on `initECDH`.
- The 32 bytes at `+0x61` are not the bare scalar at all but some
  derived form.

Either way, the doc's earlier "P-256 PRIVATE KEY SCALAR" label was
optimistic. Phase 1.5 should decode the wrapper format by reading
opcode 2 (`initECDH`) handling in `liblibre3extension.so`.

For reference, the structural offsets within the 165-byte blob:

```
+0x00  4-byte per-version cookie    (v0: 022142d2  v1: 073bda1b)
+0x04  shared header                 02 00 00 00 01 00 00 01 00 00 00 00
+0x10  shared marker (33 bytes)      00 96 95 77 4b 9a 04 53 51 fb 16 0b ec 5f 49 db
                                     df 57 45 48 50 67 78 6c de 13 08 83 d8 3d f6 96 81
+0x31  per-version 16 B              (likely an AES-CTR or AES-GCM IV)
+0x41  count = 1                     00 00 00 01
+0x45  per-version 24 B              (record header)
+0x5d  length = 32                   00 00 00 20
+0x61  32 B (likely wrapped/encrypted scalar — see warning above) ⚠️
+0x81  16 B zero padding              (or possibly an authenticator)
+0x91  per-version 20 B trailer       (probably HMAC/SHA-1)
```

For now, **treat `app_private_key[v]` as an opaque blob** that gets
passed wholesale to opcode 2; do not attempt to extract the bare
scalar in the Swift port.

Bytes at `+0x61` from each source (for reference / debugging):

- **iOS v0** offset 0x61: `c907209c6625c59e75556df21f290e52871d5a1122cc15ce473fa0aaba21f558`
- **iOS v1** offset 0x61: `de35dc31bda6cf1a945520df9112f020b1279a54071bc07e613e3d006c69a3e1`
- **Juggluco v0** offset 0x61: `5b7b96aae3ff222d4d371e7aa62cfaa09bf8421cc1da7b7b0df93433cc49fb0e`
- **Juggluco v1** offset 0x61: `e3a1fb1780a163802aa0feb1f200ac269a42b229038ca6e14d40efbc6b7b6ae8`

(Same v0 cert / pubkey on both, but different bytes here — a
strong tell that the wrapping is the missing piece.)

### `app_certificate` (162 bytes per version)

Format:

```
+0x00  hardcoded counter          03 00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10  (18 B)
+0x12  security version           00 01                                                  (2 B)
+0x14  timestamp (LE)             5f 14 9f e1                                            (4 B, 0xe19f145f)
+0x18  flags / counter            01 00 00 00 00 00 00 00                                (8 B)
+0x20  P-256 uncompressed marker  04                                                     (1 B)
+0x21  app pubkey X (32 B)
+0x41  app pubkey Y (32 B)
+0x61  P-192 ECDSA signature r (24 B)
+0x79  P-192 ECDSA signature s (24 B)
+0x91  17-byte trailer            (algorithm tag + MAC, format TBD)
```

Extracted v0 (from Frida dump):

```
v0 hex:
03000102030405060708090a0b0c0d0e0f1000015f149fe10100000000000000
000427 51fd1ef42b145a52c593ae6b5a75588a9f7eaf1c0f9985f993d58f147bb841
68422449963792dc43f38447efebbbeb4a53b3255c0be0fe1f235844a3d3299e
ba97b8e6c3170939f2778f64866f066deb915dd6629eee47
30a1e14cab75c18c4fec53f8854c87643a764f4087aec039
4c210c18865a8ff45adc3727f48b53a7
```

v0 app pubkey:
- X = `2751fd1ef42b145a52c593ae6b5a75588a9f7eaf1c0f9985f993d58f147bb841`
- Y = `684224499637 92dc43f38447efebbbeb4a53b3255c0be0fe1f235844a3d3299e`
  (concatenate without space)

### `patchSigningKey` (Swift String, 130 chars per version)

Each entry is a Swift String containing a 32-byte ASCII label
(null-padded) followed by 98 ASCII hex chars encoding a **P-192
uncompressed public key** (`04 || X(24) || Y(24)` = 49 bytes).

**v0** label `eProduction\0_Production\0...` (probably an enum-rawValue
serialization of `(environment: .production, label: .Production)`):
- X = `B69D1734F5E425BCC0576AD1F727C1311C90B6EA986F006E`
- Y = `7E9F9096F6A8284F12BF7DDFE154A3F1D45A0F2734ECABCA`

**v1** label `87853AD853B6A64180...` (build/key ID):
- X = `A2D8478990945F70A9570ADE07B155BC904D2D380647587B`
- Y = `12391701309BD10B5990C4C47C47F1F08046CB6F2DE0748D`

⚠️ **Curve is P-192 (secp192r1), not P-256.** This affects:

- `+verifyECDSA:rawData:rsSignature:` consumes a 48-byte signature, not 64.
- The `app_certificate` signature occupies 48 bytes (offsets 0x61–0x90),
  not 64 — leaving a 17-byte trailer of unknown format.
- **Apple's CryptoKit cannot do P-192.** Use `Security.framework`
  (`SecKeyVerifySignature` with `kSecAttrKeyTypeECSECPrimeRandom`,
  `kSecAttrKeySizeInBits = 192`) for the Swift port.

## Frida hooks (proven working)

The slide is `baseLibre3 - 0x100000000`. Hook impls by file offset
plus slide. **Don't hook `ECPrime256KeyPair::init` /
`initWithKeypairData:` on entry** — they crash; use `onLeave` only.

```javascript
const slide = Module.findBaseAddress('Libre3').sub(ptr('0x100000000'));

const targets = {
  // Working hooks:
  computeECDHSharedAES128: ptr('0x10001284c'),
  verifyECDSA:             ptr('0x100012650'),
  generateNonce:           ptr('0x100014d44'),
  encryptUsingCcmAES128:   ptr('0x100014DB0'),
  decryptUsingCcmAES128:   ptr('0x100014F08'),
  // Bundled crypto:
  RAND_bytes:              ptr('0x100cc00c4'),
  ECPrime256KeyPair_init:  ptr('0x10001038C'),  // ⚠️ onLeave only
};

for (const [name, fileOff] of Object.entries(targets)) {
  Interceptor.attach(fileOff.add(slide), {
    onEnter() {
      console.log(`[${name}] LR=${this.context.lr.sub(slide)}`);
    },
    onLeave(rv) { /* optional */ }
  });
}
```

Captured caller LRs (file offsets, after subtracting slide):

| Method hooked | LR (file offset) | SKB caller function |
|---|---|---|
| `+encryptUsingCcmAES128:` | `0x1000df334` | inside `packetEncrypt` at `0x1000df034` |
| `+decryptUsingCcmAES128:` | `0x1000def18` | inside `packetDecrypt` at `0x1000deb14` |
| `+verifyECDSA:` | `0x1001da134` | inside `skb_validate_patch_certificate` at `0x1001d9f8c` |
| `+generateNonce:` | `0x100222a54` | inside `challengeEncrypt` (`skb_make_random_blob`) at `0x1002229b8` |

A backtrace from `+verifyECDSA:` reached `-[Libre3.MSEvent init]` at
`0x1000e41e8`, confirming the call stack BLE event → MSEvent →
`setPatchCertificate` → `+verifyECDSA:`.

### Frida hook-budget bounds (refined 2026-05-07)

Empirically determined ceiling for hook-based instrumentation on this
binary, by handshake state:

| Mode | Idle / cached pairing | Fresh pairing (NFC drives `deriveKAuth`) |
|---|---|---|
| **Pure poller** (zero `Interceptor`, zero `Stalker`, `setInterval` reading globals) | ✅ survives | ✅ survives — only Frida mode that does |
| 4 outer-Swift `Interceptor` hooks | ✅ survives | ❌ crash on NFC tap |
| 11 outer-Swift `Interceptor` hooks (full security flow + packet hooks) | ❌ crash at T&C accept (cumulative-page-hash trip) | n/a |
| `Stalker.follow` + `addCallProbe` on registry helpers | n/a | ❌ crash post-NFC despite no `.text` patching |
| Interceptor on `+sha256FromString:` / `+aesCcm*:` / `RAND_bytes` (deep crypto) | ❌ crash at T&C accept | n/a |

Implications:

- **Pure polling is the only safe mode during fresh pairing.** All
  hook-based observation crashes the handshake, including Stalker.
  The anti-tamper layer reads thread-state / PC ranges, not just
  `.text` integrity.
- **Cached-pairing path tolerates the v1 four-hook tracer** (`initECDH`,
  `setPatchCertificate`, `deriveKAuth`, `exportKAuth`). Use it for any
  future cached-state observations.
- **Don't add a fifth hook** without budgeting an experiment to confirm
  the page-hash budget; the threshold sits between 4 and 11.

The Frida-side artifacts of these experiments live at:
- `research/frida/extract_app_priv_scalar.js` — the v1 4-hook tracer
  (works in cached state, crashes in fresh).
- `research/frida/poll_only.js` — minimal hookless poller.
- `research/frida/poll_v4_safe_follow.js` — hookless poller with
  guarded pointer-follow on `g_kAuthOut`. Confirmed kAuth plaintext is
  not capturable this way.

## Obfuscation observations

- **CFF-obfuscated functions** (control-flow flattening, classic
  Hyperion/iXGuard-style): `+computeECDHSharedAES128:` and
  `FUN_100013ec0`. Per-function state cookies (`0xE657AD74`,
  `0xC0F9FD6`) and per-function jump tables (`0x100e6a8fc`,
  `0x100e6aac0`). Plus encrypted constants assembled via `madd`
  chains. Ghidra's decompiler partially unrolls these via constant
  propagation.
- **`FUN_100013ec0` is NOT crypto.** It's a debug hex-dump utility
  (calls `_printf`/`_putchar`/`_isprint`/`FUN_100005858` log shim).
- **All other FSOpenSSL methods are plain code** — readable in the
  decompiler.
- **Libre3SKBCryptoLib and CGMSensor are plain Swift**, just
  symbol-stripped. Method names lost to `--strip-swift-symbols`, but
  the Swift class metadata + field descriptors survive (used for
  reflection by `Mirror`, BLE event routing, etc.) — that's how we
  recovered ivar names.

## Authorization completion flow (post-handshake)

`FUN_1000842f0` is the final step. It:

1. Sets `Libre3BLESensor.securityState = 0`.
2. Stores `securityContext` (the `Libre3BCSecurityContext`) into
   `Libre3BLESensor` (16-byte protocol existential — metadata + ptr).
3. Sets `wasAuthorized = 1`.
4. Stops `timerAuthentication`.
5. Allocates an `MSLibre3AuthorizationCompleteEvent`, populates
   `wrappedkAuth` and `serialNumber`, and dispatches it upward.
6. Persists kAuth into `initParam.exportedKAuth` for next session.

`MSLibre3AuthorizationCompleteEvent` (class ivar list at `0x10183e0e0`):

| Offset | Field |
|---|---|
| `+0x10` | `wrappedkAuth` |
| `+0x18` | `serialNumber` |

`libre3SensorInitParam` (the persistence struct): has fields
`dataFile`, `exportedKAuth`, `activationTime`, `isFirstConnect`,
`serialNumber`, `lastLifeCountReceived`, `hybridModeEnabled`,
`blePIN`, `lastEventReceived`, `deviceAddress`, `warmupDuration`,
`wearDuration`, `lastHistoricLifeCountReceived`, `securityVersion`.

## Per-packet AES-CCM tag length

`tag_len = 4` is hardcoded in `packetEncrypt` (`mov w5, #0x4` at
`0x1000df32c`). This is the per-packet AES-CCM tag length, matching
the value used by the challenge crypto.

(Doc previously claimed `FUN_10002e7c8` was the per-packet IV
builder. That was wrong — it's a Swift `Data` destructor. The
actual nonce assembly `seq(2) ‖ desc(3) ‖ ivEnc(8)` is portable
verbatim from DiaBLE's `Crypto.swift` and is already covered by
`Libre3TestVectors.packetDescriptorTable`. No further iOS RE
needed for this layer.)

## Workplan status

The plan is now three-phased: iOS structural RE first, then Android
binary RE to resolve the obfuscated algorithm IDs, then port to
Swift in a single coherent push.

### Phase 1 — iOS structural reverse engineering (DONE)

1. ✅ Project setup — Ghidra 12 loaded, demangler run, ivar names
   recovered.
2. ✅ Find FSOpenSSL call sites — all selectors located, both
   classes' methods enumerated via Swift class descriptors.
3. ✅ Identify the challenge crypto functions — `0x100221d9c`
   (challengeDecrypt) and `0x1002229b8` (`skb_make_random_blob`,
   the orchestrator wrapping `challengeEncrypt`) confirmed.
   Plaintext layouts pinned from Juggluco
   (`r1‖r2‖pin` in / `r2‖r1‖kEnc‖ivEnc` out).
4. ✅ Decompile `0x100221c78` — turned out to be
   `skb_unpack_challenge23` (splits 23 B → r1‖nonce1), NOT a KDF.
5. ✅ Decompile the challenge encrypt primitive — `FUN_1001da5d8` →
   `FUN_1001da7e0` (dispatcher) → `FUN_10000b280` (AES-CCM worker).
   **Confirmed: challenge crypto is plain AES-CCM-128, no KDF.**
6. ✅ Decompile `deriveKAuthFromPatchEphemeral` outer wrapper at
   `0x1002223fc` and inner worker at `0x10000b0a8`. **Result: 6-step
   registry pipeline with opaque algorithm IDs that we cannot
   decode from iOS static analysis alone.** This bounds Phase 1.
7. ✅ Refute "per-packet IV builder" hypothesis for `0x10002e7c8` —
   it's a Swift `Data` destructor, not the IV builder. (DiaBLE's
   port already has the correct IV assembly; `0x10002e7c8` was a
   red herring.)
8. ⏸ **Deferred to Phase 1.5:** decompile `metcrc` (XREFs to
   `FUN_1000067d8`) — the iOS implementation is also obfuscated;
   the Android `libcrl_dp.so` exposes the same logic via
   `DPGetActivationCommandData` and is the better starting point.
9. ⏸ **Deferred:** decode the 17-byte `app_certificate` trailer.
   Not on the critical path; doesn't affect signature verify.
10. ⏸ **Deferred to a separate pass:** capture comprehensive Frida
    vectors for every protocol method. We have enough vectors from
    the 2026-05-03 capture to validate `setPatchCertificate`,
    `packetEncrypt/Decrypt`. New vectors needed for
    `challengeEncrypt/Decrypt` and `deriveKAuthFromPatchEphemeral`,
    but they should come from the live Android app once we're
    instrumenting both ends.

### Phase 1.5 — DEPRIORITIZED (2026-05-07)

**Status: stopped after the Ghidra session that confirmed Chow-style
white-box AES.** See "2026-05-07 Ghidra session — white-box AES
confirmed" earlier in this document for the full diagnosis. The
TL;DR: the SKB ships ~700 KB of WBAES T-tables decoded at engine
init by `FUN_100b66ff8` + `FUN_100b6709c`. The export key never
exists as bare bytes in the binary; it was consumed by the build-time
table generator. Reimplementing this in Swift requires from-scratch
white-box-AES porting plus the surrounding KDF / ECDH / cipher
chains, each of which is independently white-boxed. Out of scope
given the time budget.

The work below remains the correct attack plan **if** a future
session wants to take the white-box-reimplementation route. The
text is preserved verbatim for that purpose.

---

**Why Android is still the right platform for this:**

- Android NDK builds have less aggressive symbol stripping than
  iOS App Store binaries (we already saw this: `liblibre3extension.so`
  has unstripped C++ symbols like `SecureFileStream`, `unWrapDBKey`,
  `pEngine`, `pKeyRoot` — none of which survive in iOS).
- The standalone `libSecureKeyBoxJava.so` gives us a **reference
  decompilation of the same WhiteCryption Engine dispatcher** — the
  per-build IDs differ, but the dispatcher logic and arg shapes
  match.
- iOS FairPlay + Swift name-stripping make the same code harder to
  read in the iOS binary.

**Setup status:**

1. ✅ Android libraries staged at
   `research/android/arm64-v8a/` (in this repo).
2. ✅ ELF metadata confirmed (stripped arm64, BuildIDs recorded,
   dependencies are just `liblog/libm/libdl/libc`).
3. ✅ JNI surface mapped: `liblibre3extension.so` and `libcrl_dp.so`
   both export only `JNI_OnLoad` — `process1`/`process2`/
   `DPGetActivationCommandData` are all bound via `RegisterNatives`.
   `libSecureKeyBoxJava.so` exports 32 named WhiteCryption JNI
   methods.

**`libcrl_dp.so` Ghidra targets (do this FIRST — small, focused, independent):**

4. ⬜ Load `libcrl_dp.so` into a fresh Ghidra project. Confirm size
   (711 KB) and that it's standalone (no SKB dependency).
5. ⬜ Find `JNI_OnLoad` (exported, at offset `0x2d1c`, 8480 bytes).
   Walk it to find the `RegisterNatives` call and recover the four
   bound names (`ABT_LIB_NFC_GetActivationCommandData`,
   `ABT_LIB_NFC_Activation`, `ABT_LIB_NFC_ActivationComplete`,
   `ABT_LIB_GetSensorActivationTime`) and their function pointers.
6. ⬜ Decompile `ABT_LIB_NFC_GetActivationCommandData` (Juggluco's
   `DPGetActivationCommandData`) — signature
   `jint(JNIEnv*, jclass, jbyteArray out, jlong time, jlong account)`.
   Decode the `metcrc(time, accountId)` algorithm: 10-byte payload
   following `02 A0 7A` (activation) or `02 A8 7A` (transfer). Pin
   against our captured triple
   `(time≈2026-05-03T20:47:33Z, accountId=5302bd69-…, metcrc=65B4F7696350E2B4BC24)`.

**`libSecureKeyBoxJava.so` Ghidra targets (reference decompile):**

7. ⬜ Load `libSecureKeyBoxJava.so` into a separate Ghidra project.
   Decompile the small set of Engine entry handlers
   (`Java_com_whitecryption_skb_Engine_createDataFromExported`,
   `_Engine_createKeyAgreement`, `_Engine_createCipher`,
   `_Engine_createTransform`, `_KeyAgreement_computeSecret`,
   `_SecureData_derive`, `_SecureData_export`). Goal: a clean view of
   each entry's argument layout — what `(alg, sub, mode, params, …)`
   looks like on the wire and how it gets normalized before reaching
   the registry.
8. ⬜ Identify the registry-walker function inside
   `libSecureKeyBoxJava.so` (analogous to iOS `0x100aaa6d0` /
   `0x100aaa7b0`). The dispatcher function will be the same shape.

**`liblibre3extension.so` Ghidra targets (the main event):**

9. ⬜ Load into Ghidra. Find `JNI_OnLoad` (offset `0x1a9b0`, 11652 B)
   and walk it to recover `process1` / `process2` function pointers
   bound against
   `com/adc/trident/app/frameworks/mobileservices/libre3/security/Libre3SKBCryptoLib`.
10. ⬜ Decompile `process1`/`process2`. Each should be a small
    switch on `op` (1–9). Identify each opcode handler.
11. ⬜ For opcode 2 (`initECDH`) — decode the call sequence: it
    must contain `Engine.setExportKey`/`setDeviceId` (probably called
    once globally, before opcode 2) plus `Engine.createDataFromExported`
    on the 165-B `app_private_key` blob. Confirm the 32 B at `+0x61`
    are the wrapped private; the rest is WhiteCryption export-format
    framing (header + IV + record header + ciphertext + auth tag).
12. ⬜ For opcode 5 (`generateAppEphemeralPublicKey`) — should be
    `Engine.generateSecureData(P-256)` followed by
    `KeyAgreement.getPublicKey` (or the SecureData equivalent). 65-B
    output.
13. ⬜ For opcode 6 (`setPatchEph + deriveKAuth`) — the keystone.
    Expected sequence:
    - `Engine.createKeyAgreement(...)` bound to the app private from
      opcode 2 → ECDH context.
    - One or two `KeyAgreement.computeSecret(patchEph_bytes)` calls
      against the patch ephemeral and (probably) the patch static
      pubkey extracted from the cert.
    - One or two `SecureData.derive(...)` calls implementing the KDF
      chain that produces `kAuth`.
    Record the per-build IDs at each call so we can correlate to iOS
    `0x31d921aa`, `0x67b3ac1`, `0x26e5fe85`, `0x62065f69`.
14. ⬜ For opcode 7 (`challengeEncrypt`) — confirm
    `Engine.createCipher(AES, 128, CCM, params)` →
    `Cipher.processBuffer/processFinal`. Match per-build IDs
    `0x2f320ad5`/`0x17b8051a`.
15. ⬜ For opcode 9 (`exportKAuth`) — confirm `SecureData.export(...)`
    on the kAuth handle. Decode the 149-B blob layout.

**Validation across iOS and Android:**

16. ⬜ For each opcode handler, cross-reference with the iOS function
    we already mapped (e.g. opcode 6 ↔ iOS `FUN_10000b0a8`). Confirm
    structural equivalence.
17. ⬜ Build a per-build-ID resolution table: each ID seen on iOS
    paired with the WhiteCryption Engine entry it identifies and the
    standard primitive that entry configures.
18. ⬜ Validate end-to-end against Juggluco's reference test vectors
    (`libre3init.java:45-61`) — feeding the same patch ephemeral
    through any candidate Swift reimplementation must produce the
    same 149-B `AuthKey`.

**Tracer hygiene (lessons from 2026-05-05 night pass):**

The Phase 1.5 Frida tracer crashed the app on its first run because
it hooked SKB-internal workers (`crc32Worker @ 0x67d8`,
`kAuthDerivationWorker @ 0xb0a8`, `challengeAESCCMWorker @ 0xb280`).
With WhiteCryption now identified, we know those internals are
guarded by `invCheck`/`invCount`/`flagged` invariant counters that
verify their own `.text` bytes — `Interceptor.attach` patches the
prologue, which trips those invariants. The fixed tracer should:

- **Hook only at the Swift protocol layer and at the FSOpenSSL ObjC
  wrapper layer** (which lives outside the SKB engine). Drop
  `crc32Worker`, `kAuthDerivationWorker`, `challengeAESCCMWorker`.
- For `metcrc`, hook the outer wrapper on `Libre3SKBCryptoLib`
  (whichever method calls into the CRC chain), not the inner CRC
  worker.
- For ECDH steps inside `deriveKAuthFromPatchEphemeral`, hook only
  the outer wrapper at `0x1002223fc`. Capture inputs/outputs at the
  Data boundary.
- Keep limits on per-hook fire counts. Backtraces are expensive —
  capture them only on the first call per hook.

The 2026-05-05 17:21 run after dropping the SKB-internal hooks
captured `exportKAuth @ 0x223134` firing twice from caller
`0x1000c49c8` with consistent args (`x0=0x283912340`,
`x1=0x186735c28`), both returning `1`. No handshake ran in that
session — just app startup / state probing. Open question: the iOS
function we labeled `exportKAuth` (388 bytes, touches `exportedkAuth`,
`isPreAuthorized`, `sensor`) may actually be the **authorization
completion event handler** (returns `1` = success status, not the
149-B blob). The blob-producing call is likely a sibling. To
confirm, hook `0x100223134` and watch return values during a fresh
handshake — if always `1`, the actual blob-getter is elsewhere
(probably reads `CGMSensor.exportedkAuth` directly via Swift property
access, no separate function).

### Phase 2-prime — Read-only Swift app (the shippable path)

After the 2026-05-07 verdict, this is the path that produces working
glucose readings on a Swift app within reasonable time.

**Concept.** Pair the sensor with Abbott's official app on the
jailbroken phone *once*. Use Frida to capture `kEnc`/`ivEnc` (the
per-session packet AES-CCM key + IV — plaintext at the FSOpenSSL ObjC
boundary, confirmed safe to hook). Persist them. The Swift app then
does *only* read-only packet AES-CCM with those captured keys — no
kAuth, no SKB engine, no pairing handshake of its own. For each new
sensor: one-time Abbott-app + Frida pairing, then the Swift app takes
over read-only.

**Why this works.**

1. The packet AES-CCM key is not in a SecureData — once kAuth has
   been used to derive `kEnc`/`ivEnc` (in `challengeDecrypt`), those
   values live as plaintext in the `Libre3BCSecurityContext` ivars
   `+0x18` (k_enc, 16 B) and `+0x20` (iv_enc, 8 B). And they are
   passed as plaintext ObjC arguments to `+encryptUsingCcmAES128:key:iv:tag_len:`
   on every outgoing packet.
2. `+encryptUsingCcmAES128:` (`0x100014DB0`) and
   `+decryptUsingCcmAES128:` (`0x100014F08`) are explicitly proven
   safe to Interceptor-attach (per the doc's "Frida hooks (proven
   working)" section, with captured caller LRs).
3. The packet protocol is fully decoded (DiaBLE has the descriptor
   table + nonce assembly + CryptoSwift CCM impl ready to drop in).

**What we still don't have (limitations of this approach).**

- The Swift app cannot pair sensors on its own. Each sensor needs
  Abbott's app + a one-shot Frida capture to bootstrap.
- `kEnc`/`ivEnc` are per-session — typically per BLE connection.
  Re-connect = new keys. This means Frida has to be running during
  the official-app handshake, not just at sensor-activation time.
  Practical workflow: keep Frida attached while Abbott's app
  reconnects, capture every fresh `(kEnc, ivEnc)` pair, immediately
  feed it to the Swift app via shared file/database.
- This is jailbreak-only. Not App Store distributable. Daily-driver
  on a stock iPhone is not achievable via this path alone.

**Deliverables.**

1. **`v5 Frida script`** — a single-purpose Interceptor on
   `+encryptUsingCcmAES128:` filtered by LR ∈ `0x1000df034..0x1000df450`
   (the `packetEncrypt` body). Captures `key` (16 B) and `iv` (8 B)
   plaintext. Attaches to the running Libre 3 app, never crashes
   (single-hook budget, proven safe path). Writes captures to a JSON
   file keyed by sensor serial.
2. **Swift `Libre3SecurityProtocol` implementation** — implements
   `setPatchCertificate`, `generateAppEphemeralPublicKey`,
   `packetEncrypt`, `packetDecrypt`. The `kAuth`-dependent methods
   (`initECDH`, `deriveKAuthFromPatchEphemeral`,
   `challengeEncrypt`/`Decrypt`, `exportKAuth`) throw a sentinel
   error indicating "use captured-key mode." The
   `Libre3BCSecurityContext` accepts pre-captured `kEnc`/`ivEnc` via
   an alternate initializer.
3. **Per-sensor key store** — Swift code that loads
   `(sensorSerial, kEnc, ivEnc)` triples from the Frida JSON and
   wires them into a fresh `Libre3BCSecurityContext` on each BLE
   reconnect.
4. **Smoke test** — Swift app connects to a paired sensor, decrypts
   packet stream end-to-end, displays glucose. Validates against
   captured 2026-05-03 transcript byte-for-byte before going live.

Time estimate: 3–5 sessions, all in Swift + DiaBLE port + one Frida
script. Zero new RE.

### Phase 2 — Swift port (paused until Phase 1.5 is done)

1. ⬜ Add CryptoSwift SPM dependency.
2. ⬜ Port `packetEncrypt` / `packetDecrypt` (drop-in from DiaBLE).
3. ⬜ Implement `setPatchCertificate` (P-192 ECDSA via Security.framework).
4. ⬜ Implement `generateAppEphemeralPublicKey` (CryptoKit).
5. ⬜ Implement `generateNFCActivationPayload` for both prefixes
   (using the metcrc decoded from `libcrl_dp.so` in Phase 1.5).
6. ⬜ Implement `challengeEncrypt` / `challengeDecrypt` as plain
   AES-CCM-128 with `kAuth` as key, tag_len=4 (CryptoSwift).
   No KDF needed — confirmed 2026-05-05 evening pass.
7. ⬜ Implement `initECDH` — load `app_private_key` blob and unwrap
   the embedded SecureData using the export-key root identified in
   Phase 1.5. **The Frida runtime-extraction fallback is now ruled
   out (2026-05-07):** the bare scalar never materializes in memory,
   and any hook that could observe it crashes the handshake. The
   unwrap recipe must come from static RE on `libSecureKeyBoxJava.so`
   (`Engine.createDataFromExported` — deterministic, build-time-fixed,
   one pass solves it forever).
8. ⬜ Implement `deriveKAuthFromPatchEphemeral` using the algorithms
   decoded in Phase 1.5 from `liblibre3extension.so`. Two ECDH ops +
   a KDF chain — primitives confirmed by then.
9. ⬜ Implement `exportKAuth` (and the cached-path entry point).
   This may end up being optional if we always run the fresh path.
10. ⬜ End-to-end smoke test — fresh activation and take-over, both
    against a live Libre 3 sensor.

## Swift port plan (for after Phase 1)

The steps below apply once the Ghidra / Frida pass in Phase 1 is
complete. Until then this section is a forward-looking spec rather
than active work — see "Strategic context" for why we're not
porting incrementally.

### Step 1: Update `Libre3ResearchMaterial.swift` with extracted blobs

Add these arrays:

```swift
extension Libre3ResearchMaterial {
    /// Static device identity, indexed by securityVersion.
    /// Extracted verbatim from the iOS Libre3 binary's lazy-init globals.

    /// 165-byte serialized wrapper. The decoded P-256 scalar is at +0x61.
    static let appPrivateKeyBlob: [Data] = [
        Data(hex: "022142d2..."),  // v0, full 165 B
        Data(hex: "073bda1b..."),  // v1, full 165 B
    ]

    /// 32-byte P-256 private key scalar.
    static let appPrivateKey: [Data] = [
        Data(hex: "c907209c6625c59e75556df21f290e52871d5a1122cc15ce473fa0aaba21f558"),  // v0
        Data(hex: "de35dc31bda6cf1a945520df9112f020b1279a54071bc07e613e3d006c69a3e1"),  // v1
    ]

    /// 162-byte signed certificate (P-256 pubkey + P-192 ECDSA signature).
    static let appCertificate: [Data] = [
        Data(hex: "030001020304..."),  // v0
        Data(hex: "030001020304..."),  // v1
    ]

    /// 49-byte uncompressed P-192 public key (`04 || X(24) || Y(24)`).
    static let patchSigningKey: [Data] = [
        Data(hex: "04B69D1734F5E425BCC0576AD1F727C1311C90B6EA986F006E" +
                  "7E9F9096F6A8284F12BF7DDFE154A3F1D45A0F2734ECABCA"),  // v0
        Data(hex: "04A2D8478990945F70A9570ADE07B155BC904D2D380647587B" +
                  "12391701309BD10B5990C4C47C47F1F08046CB6F2DE0748D"),  // v1
    ]
}
```

### Step 2: Add validation tests to `Libre3TestVectors.swift`

```swift
/// Verify the extracted P-256 scalar's pubkey matches the certificate's pubkey.
func test_appPrivateKeyMatchesCertificatePubkey() throws {
    for v in 0..<2 {
        let priv = try P256.Signing.PrivateKey(
            rawRepresentation: Libre3ResearchMaterial.appPrivateKey[v]
        )
        let pubXY = priv.publicKey.rawRepresentation  // 64 B (X || Y)

        let cert = Libre3ResearchMaterial.appCertificate[v]
        let certXY = cert.subdata(in: 0x21 ..< 0x61)  // 64 B

        XCTAssertEqual(pubXY, certXY,
            "v\(v): app_private_key scalar must produce the pubkey in app_certificate")
    }
}

/// Verify the captured 162-byte certificate is one of the per-version blobs.
func test_capturedCertificateMatchesExtractedTable() {
    XCTAssertTrue(
        Libre3ResearchMaterial.appCertificate.contains(
            Libre3ResearchMaterial.capturedAppCertificate162B
        )
    )
}

/// Verify our existing patchSigningPublicKeyLevel1 matches one of the
/// per-version patch signing keys.
func test_patchSigningKeyLevel1IsInTable() {
    XCTAssertTrue(
        Libre3ResearchMaterial.patchSigningKey.contains(
            Libre3ResearchMaterial.patchSigningPublicKeyLevel1
        )
    )
}

/// Verify ECDSA-P192 signature on captured certificate.
func test_capturedCertificateSignatureVerifiesP192() throws {
    let cert = Libre3ResearchMaterial.capturedAppCertificate162B
    let signedRange  = cert.subdata(in: 0   ..< 0x61)  // header + pubkey
    let signatureRS  = cert.subdata(in: 0x61 ..< 0x91) // r || s, 48 B (P-192)

    // Try v0 then v1, with SHA-256 then SHA-1:
    var verified = false
    for v in 0..<2 {
        for hash in [SecKeyAlgorithm.ecdsaSignatureMessageX962SHA256,
                     .ecdsaSignatureMessageX962SHA1] {
            if try verifyP192ECDSA(
                pubKey: Libre3ResearchMaterial.patchSigningKey[v],
                hashAlg: hash,
                message: signedRange,
                signatureRS: signatureRS
            ) {
                verified = true
                print("Captured cert verified with patchSigningKey v\(v) using \(hash)")
            }
        }
    }
    XCTAssertTrue(verified)
}
```

The `verifyP192ECDSA` helper uses `Security.framework`:

```swift
import Security

func verifyP192ECDSA(pubKey: Data, hashAlg: SecKeyAlgorithm,
                     message: Data, signatureRS: Data) throws -> Bool {
    let attrs: [String: Any] = [
        kSecAttrKeyType as String:  kSecAttrKeyTypeECSECPrimeRandom,
        kSecAttrKeyClass as String: kSecAttrKeyClassPublic,
        kSecAttrKeySizeInBits as String: 192,
    ]
    var error: Unmanaged<CFError>?
    guard let key = SecKeyCreateWithData(pubKey as CFData, attrs as CFDictionary, &error)
    else { throw error!.takeRetainedValue() }

    let der = derEncodeECDSA(rs: signatureRS, componentSize: 24)
    return SecKeyVerifySignature(key, hashAlg, message as CFData, der as CFData, &error)
}

func derEncodeECDSA(rs: Data, componentSize: Int) -> Data {
    let r = rs.prefix(componentSize)
    let s = rs.suffix(componentSize)
    func encInt(_ v: Data) -> Data {
        var buf = Data(v.drop(while: { $0 == 0 }))
        if buf.first ?? 0 >= 0x80 { buf.insert(0x00, at: 0) }  // pad to keep positive
        return Data([0x02, UInt8(buf.count)]) + buf
    }
    let body = encInt(Data(r)) + encInt(Data(s))
    return Data([0x30, UInt8(body.count)]) + body
}
```

### Step 3: Scaffold the three Swift classes

**Add CryptoSwift to the project first.** The packet AES-CCM layer
needs `CryptoSwift`'s `CCM` block mode (CryptoKit has no CCM and
CommonCrypto only does GCM). Add via SPM in the Xcode project:
`https://github.com/krzyzanowskim/CryptoSwift`.

```swift
final class Libre3SKBCryptoLib {
    let PUBLIC_KEY_TYPE_UNCOMPRESSED: Int8 = 4
    var patchSigningKey: NSData?
    var securityVersion: UInt = 0
    var max_key_index:   UInt = 0
    var app_private_key: Data = Data()
    var app_certificate: Data = Data()

    /// Equivalent of FSOpenSSL's setPatchCertificate validation,
    /// but in pure Swift via Security.framework.
    func setPatchCertificate(_ cert: Data) -> Bool {
        guard let signingKey = self.patchSigningKey as Data? else { return false }
        let signedRange = cert.subdata(in: 0   ..< 0x61)
        let sigRS       = cert.subdata(in: 0x61 ..< 0x91)
        return (try? verifyP192ECDSA(
            pubKey: signingKey, hashAlg: .ecdsaSignatureMessageX962SHA256,
            message: signedRange, signatureRS: sigRS
        )) ?? false
    }
}

final class Libre3BCSecurityContext {
    var packetDescriptorArray: [PacketDescriptor]
    var k_enc:  Data = Data(count: 16)
    var iv_enc: Data = Data(count: 8)
    var nonce:  Data = Data(count: 7)
    var outCryptoSequence: UInt32 = 0

    init() {
        self.packetDescriptorArray = Libre3TestVectors.packetDescriptorTable
    }

    func packetEncrypt(plaintext: Data, descriptor: PacketDescriptor) -> Data { /* TBD */ fatalError() }
    func packetDecrypt(ciphertext: Data, descriptor: PacketDescriptor) -> Data { /* TBD */ fatalError() }
}

final class CGMSensor: Libre3SecurityProtocol {
    var cryptoLib: Libre3SKBCryptoLib
    var securityContext: Libre3BCSecurityContext
    var patchEphemeral: Data = Data()
    var r1: Data = Data(count: 16)
    var r2: Data = Data(count: 16)
    var nonce1: Data = Data(count: 7)
    var kEnc: Data = Data(count: 16)
    var ivEnc: Data = Data(count: 8)
    var exportedkAuth: Data = Data()
    var securityLibInitialized: Bool = false
    var isPreAuthorized: Bool = false
    var securityVersion: UInt = 0

    init() {
        self.cryptoLib = Libre3SKBCryptoLib()
        self.securityContext = Libre3BCSecurityContext()
    }

    func resetCryptoContext() {
        patchEphemeral = Data()
        r1 = Data(count: 16); r2 = Data(count: 16); nonce1 = Data(count: 7)
        kEnc = Data(count: 16); ivEnc = Data(count: 8)
        exportedkAuth = Data()
        securityLibInitialized = false; isPreAuthorized = false
    }

    func initECDH(securityVersion: UInt) -> Bool {
        guard !cryptoLib.securityLibInitialized else { return true }
        self.securityVersion = securityVersion
        cryptoLib.securityVersion = securityVersion
        cryptoLib.app_private_key = Libre3ResearchMaterial.appPrivateKey[Int(securityVersion)]
        cryptoLib.app_certificate = Libre3ResearchMaterial.appCertificate[Int(securityVersion)]
        cryptoLib.patchSigningKey = Libre3ResearchMaterial.patchSigningKey[Int(securityVersion)] as NSData
        cryptoLib.securityLibInitialized = true
        return true
    }

    func setPatchCertificate(_ cert: Data) -> Bool { cryptoLib.setPatchCertificate(cert) }
    func setPatchEphemeralPublicKey(_ data: Data) { self.patchEphemeral = data }

    func generateAppEphemeralPublicKey() -> Data { /* CryptoKit P256 */ fatalError() }
    func deriveKAuthFromPatchEphemeral(_: Data)   { /* TBD */ fatalError() }
    func challengeEncrypt(nonce1: Data, plaintext: Data) -> Data { /* TBD */ fatalError() }
    func challengeDecrypt(nonce: Data, ciphertext: Data) -> Data { /* TBD */ fatalError() }
    func generateNFCActivationPayload(time: UInt32, accountId: UUID) -> Data { /* TBD */ fatalError() }
    func exportKAuth() -> Data { isPreAuthorized = true; return exportedkAuth }
}
```

### Step 4: Implement methods in order, each with a pinning test

Items marked **[DiaBLE]** can be lifted with minor edits from
`DiaBLE/DiaBLE/Crypto.swift`
and `Libre3.swift` (see "Reusable Swift code from DiaBLE" above).

1. **`setPatchCertificate(_:)`** — first because we have the test
   vector in `Libre3TestVectors.patchCertificateSignatureVerifies`.
   Pure Security.framework P-192 ECDSA verify; no DiaBLE counterpart.
2. **`generateAppEphemeralPublicKey()`** [DiaBLE] — CryptoKit
   one-liner via `Crypto.swift:14-21`; verify by shape (65 B, leading `0x04`).
3. **`packetEncrypt` / `packetDecrypt`** [DiaBLE] — port directly from
   `Crypto.swift:37-70`. Confirm nonce assembly and on-wire format
   `ct ‖ tag(4) ‖ seqLE16(2)` against `bcrypt.cpp` and our captured
   packet round-trips. (`FUN_10002e7c8` in the iOS binary just
   reproduces this same nonce build; we can ignore it once the
   Swift port matches Juggluco's behavior byte-for-byte.)
4. **`generateNFCActivationPayload(time:accountId:)`** — pin against
   the captured `(time≈2026-05-03T20:47:33Z, accountId=5302bd69-…,
   metcrc=65B4F7696350E2B4BC24)` triple. Also requires decompiling
   the metcrc function (XREFs to `FUN_1000067d8`).
5. **`challengeEncrypt(nonce1, plaintext)`** — plaintext layout
   `r1(16) ‖ r2(16) ‖ blePIN(4)`; ciphertext pinned against captured
   40-byte output. Uses the KDF over `kAuth ‖ nonce1` extracted in
   Phase 1 step 4.
6. **`challengeDecrypt(nonce, ciphertext)`** — uses the same KDF.
   Decrypt into 56 bytes laid out as
   `r2(16) ‖ r1(16) ‖ kEnc(16) ‖ ivEnc(8)`; verify r2/r1 match the
   sent values. Pin against captured `kEnc=08D1…`/`ivEnc=…9849F0AF`.
7. **`deriveKAuthFromPatchEphemeral(_:)`** — uses two ECDH operations
   on the bundled OpenSSL. Validate by feeding fresh handshake data.
8. **End-to-end smoke test** on jailbroken phone or Android sensor.

## Out of scope here, but worth bookmarking

- **Realm encryption-key unwrap.** The 92-byte `RealmEncryptionKey` blob
  in `com.abbott.libre3.de.plist` unwraps to a 64-byte AES-256-CTR + HMAC
  key for `trident.realm`. Likely AES-GCM (12-byte nonce + 16-byte tag
  matches the 92 - 64 = 28-byte overhead exactly). The iOS app's
  `unWrapDBEncryptionKey` is the function. Useful for separately reading
  the official app's stored sensor data on jailbroken devices, but not
  required for the daily-phone goal.

- **`.elog` log files.** 16-byte header looks like
  `version=1 (LE u32) | keyLen=64 (LE u32) | blockLen=16 (LE u32) | 0`.
  Ignored for now.

- **Cached-pairing path.** When `exportedkAuth` is non-empty,
  `FUN_1001d9c44` calls `FUN_100122c14` to parse the cached blob and
  restore session state without re-doing ECDH. The fresh-pairing path
  (with empty `exportedkAuth`) is enough for the daily-phone goal;
  cached-pairing can be ported later.

- **The 17-byte trailer of `app_certificate`.** Format unknown;
  probably 1 byte of algorithm/version tag + 16-byte authenticator.
  Doesn't affect signature verification (which signs only bytes
  `0..0x61`), so safe to ignore for the port.



