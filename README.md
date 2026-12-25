# Monkey Boxing 1.05 — MOD APK with Android 14–17 compatibility fixes (32-bit ARM)

Download the APK from the [v1.05-a16fix2 release](../../releases/tag/v1.05-a16fix2).

> **Update (a16fix2):** the first build (`v1.05-a16fix`) crashed on startup in real `libunity.so`
> during its static constructors. Root cause: the legacy proxy loader ignored `STT_GNU_IFUNC` on
> Android 10+ bionic libc, so `memset` (and other string/memory functions) jumped to the IFUNC
> resolver instead of the implementation; `memset` never cleared the allocator's radix-tree root and
> the game crashed at `libunity+0x68d84`. `v1.05-a16fix2` fixes the proxy relocation handler in both
> `libunity.so` and `libmono.so` to call the IFUNC resolver properly. See `ANALYSIS.md` for the full
> crash trace and patch details.

Unofficial compatibility rebuild of **Monkey Boxing 1.05** (Crescent Moon Games), based on the
apk-mod.co mirror of the same 1.05 release whose entire game payload is byte-identical to the
PlayMods 1.05 mirror. The original agmod.org download link (`i.getspace.lt/cloud/s/kGfjcnEdYN3L5p7`)
is dead ("This service has been discontinued"), so the exact agmod file could not be recovered.

- Package `com.crescentmoongames.monkeyboxing`, versionName 1.05 (versionCode 105)
- minSdk 9 (Android 2.3), **targetSdk 15 kept** (see below)
- ABI: `armeabi` only (32-bit ARM with VFP) — requires a 32-bit-capable phone (Galaxy A16 5G qualifies)
- Output: `MonkeyBoxing-v1.05-mod-a16fix2.apk` — 17,476,665 bytes
- SHA-256: `34d53ef22952a348b5feee7e8f39eb8c374db7132a8c4d1858c6b7e32fd5ffcf`

## What was patched

### Mod: Unlocked all props
`Player.InitPropLock` in `assets/bin/Data/Managed/Assembly-CSharp.dll` called
`BitArray.Reset(true)` (lock all 256 prop slots) then unlocked only slot 0. One IL byte is changed
(`0x17` → `0x16`, `ldc.i4.1` → `ldc.i4.0`) so `Reset(false)` clears every lock bit: all hats, gloves,
helmets and other customization props are unlocked from the start.

**About "Unlimited Money":** Monkey Boxing 1.05 has no currency, shop, purchase or money field or
method anywhere in its `.NET` assembly (only `TotalScore`/`CheckPointScore` stats and achievements).
The agmod "Unlimited Money" label is generic template text and cannot be implemented because no
such system exists in this version. The "Unlocked all" feature is implemented as above.

### Android 10–17 compatibility (IFUNC fix)
- **Proxy loader stubs patched for `STT_GNU_IFUNC`.** On Android 10+ bionic libc exports `memset`,
  `memcpy`, `memmove`, `strcpy`, `strcat`, `strcmp`, `strlen` (and several `_chk`/`stpcpy` variants)
  as GNU indirect functions (type 10). The embedded old linker in `lib/armeabi/libunity.so` and
  `libmono.so` computed `load_bias + st_value` without checking the symbol type, putting the **IFUNC
  resolver address** into the real engine's GOT. The first `memset` call in `libunity.so`'s allocator
  therefore returned a function pointer without clearing memory, and the allocator crashed on its
  first tree lookup. Both proxy stubs are now patched to detect `STT_GNU_IFUNC` in the relocation
  handler and call the resolver (hwcap 0 → baseline ARM implementation) at load time. This affects
  every IFUNC symbol used by the engines (`memset`/`memcpy`/`memmove`/`strcpy`/`strcat`/`strcmp`/`strlen`),
  not just `memset`.
- **Existing unsigned `mmap`/`mprotect` checks left as-is.** Unlike the Captain America build, this
  newer packer variant already checks `mmap`/`mprotect` results against only `-1` (`cmn r0,#1; beq`),
  so the signed-comparison `no vspace available` bug does not exist here.
- **targetSdk 15 kept deliberately.** Both proxy stubs contain `DT_TEXTREL` plus a relocation into
  `.text`; Android 6+ system linker rejects text relocations for targetSdk ≥ 23. The embedded loader
  also needs legacy SELinux `execmod`, denied to targetSdk ≥ 29. Raising targetSdk would break startup.
- **Manifest:** added `android:extractNativeLibs="true"`, `android:usesCleartextTraffic="true"`,
  `android:allowNativeHeapPointerTagging="false"`, `android:memtagMode="off"`,
  `android:gwpAsanMode="never"`. Launcher activities, minSdk 9, targetSdk 15, permissions unchanged.
- **Packaging:** `classes.dex`, resources, the real engines in `assets/libs/armeabi-vfp/` and all
  other entries are byte-identical to the source; compression modes preserved. Re-signed
  (v1/v2/v3, debug key) and zipaligned.

Full crash analysis, patch offsets, disassembly evidence, install steps and troubleshooting: see
**ANALYSIS.md** in the release assets.

## Install

Requires a 32-bit-capable phone (`getprop ro.product.cpu.abilist32` must contain `armeabi-v7a` or
`armeabi`). Because targetSdk is 15, Android 15/16 blocks normal installs
(`INSTALL_FAILED_DEPRECATED_SDK_VERSION`) — use one of:

**With adb:**
```
adb uninstall com.crescentmoongames.monkeyboxing   # old install has a different signature
adb install --bypass-low-target-sdk-block MonkeyBoxing-v1.05-mod-a16fix2.apk
```

**Without a computer (Shizuku route):**
1. Copy the APK to the phone.
2. Install **Shizuku** and start it via Developer options → Wireless debugging.
3. Install **Install with Options** (github.com/zacharee/InstallWithOptions), grant Shizuku access,
   select the APK, enable **Bypass Low Target SDK Block**, install.

Notes:
- Uninstall any existing install first (different signing key; old data/saves are erased, which also
  clears old prop-lock saves so the unlocked props take effect).
- Disable Samsung Auto Blocker if sideloading is blocked (Settings → Security and privacy → Auto Blocker).
- On first launch Android shows a one-time "This app was built for an older version of Android"
  warning (targetSdk < 28) — tap OK to continue.
- Expected success logcat: `D/proxy: Added shared lib /assets/libs/armeabi-vfp/libmono.so 0x...` and
  `.../libunity.so 0x...` with no `no vspace available`, `has text relocations`, or
  `UnsatisfiedLinkError`.

## Checksums

- Source APK (apk-mod.co mirror): `9e2bbd3ca3becb0c1d981cbb8b38a13e11f76417797610f592ae56163914e857`
- This build (`a16fix2`): `34d53ef22952a348b5feee7e8f39eb8c374db7132a8c4d1858c6b7e32fd5ffcf`
- Superseded crashing build (`a16fix`): `339532b3281446cda33c79f881255228f2612f5ee7a67b0d96916442ebc3e72a`

## Notes

- Not tested on physical hardware by the builder; statically verified (signature v1/v2/v3, zipalign,
  zip integrity, entry diff, ARM/IL disassembly) and the new relocation shim was executed in a
  Unicorn ARM emulator for IFUNC and normal symbol paths. If it still fails, capture the logcat
  commands listed in `ANALYSIS.md`.
- Monkey Boxing © Crescent Moon Games. Unofficial preservation build only.
