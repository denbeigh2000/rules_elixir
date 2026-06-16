# prebuilt-otp example (scaffold)

Builds an Elixir app against a **prebuilt, relocatable OTP** and a **precompiled
Elixir** — neither is compiled from source. This is the "portable OTP" path:
fetch arch-specific runtime artifacts and stage them as tree artifacts addressed
at runtime via `$ERL_ROOTDIR`.

> ⚠️ **Scaffold.** `MODULE.bazel` contains `PLACEHOLDER_*` values and will not
> build until you fill them in. The arch constraints are mandatory for prebuilt
> OTP (it is architecture-specific).

## What you need to fill in (`MODULE.bazel`)

1. **OTP tarball** (`erlang_config.erlang_from_prebuilt_tarball`)
   - `url` / `sha256`: a relocatable OTP release tarball — exactly the output of
     an `erlang_build` `//...:otp-<name>_build` target in rules_erlang. Produce one with:
     ```
     bazel build @erlang_config//<name>:otp-<name>_build   # in a workspace that builds OTP from source
     ```
     then host the resulting tarball and point `url` at it.
   - `version`: OTP version prefix (validated against the tarball's `OTP_VERSION`).
   - `target_compatible_with` / `exec_compatible_with`: the arch/OS the prebuilt
     targets (e.g. `@platforms//cpu:x86_64`, `@platforms//os:linux`).

2. **Elixir release** (`elixir_config.internal_elixir_from_prebuilt`)
   - `url` / `sha256`: a precompiled Elixir release archive with `bin/` + `lib/`
     at its root (set `strip_prefix` if they are nested under a directory).
   - `otp`: the name of the prebuilt OTP installation above (`"prebuilt"` here).
   - `erlang_version`: must match the OTP version, for platform constraints.

## How it works

- `erlang_from_prebuilt_tarball` runs the tarball through `erlang_release_archive`,
  producing the same relocatable `OtpInfo` (a `release_dir` tree, `erlang_home = None`)
  that every rules_mix rule already consumes — so **no rule changes are needed** for
  prebuilt OTP.
- `internal_elixir_from_prebuilt` `http_archive`s the Elixir release and stages it
  via the `elixir_prebuilt` rule (extract, no `make`), reusing the internal Elixir
  toolchain wiring.

## Build

```
bazel build //...
```

(Once placeholders are populated. Elixir is architecture-independent, so the same
precompiled Elixir works across targets; only the OTP/ERTS half is arch-specific.)
