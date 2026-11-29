# synaplan-base-php

Production-tuned FrankenPHP + PHP 8.5 base image for the [Synaplan](https://github.com/metadist/synaplan) AI knowledge platform and its plugins.

This image is **the foundation for both the production cluster and the open-source dev image**, so the same opcode cache sizing, JIT tuning, error hardening, and runtime behavior shows up everywhere — without each downstream Dockerfile having to re-derive sensible defaults.

```
ghcr.io/metadist/synaplan-base-php:<tag>
```

Published as a **multi-arch manifest list for `linux/amd64` + `linux/arm64`**, so the same tag works on x86 servers, Graviton/Ampere nodes, and Apple Silicon laptops without an emulation penalty at runtime.

---

## What is in the image

| Component | Version / source | Notes |
|-----------|------------------|-------|
| FrankenPHP | `dunglas/frankenphp:php8.5-bookworm` | PHP 8.5, mod_caddy, worker mode capable; the build fails below PHP 8.5.13 (2026-11-19 security release, including CVE-2026-129474 / CVE-2026-129496). Debian packages come from bookworm-security at build time; bump `OS_PACKAGES_REV` in the Dockerfile to refresh them |
| PHP extensions | `pdo_mysql`, `mysqli`, `exif`, `pcntl`, `bcmath`, `gd`, `imagick`, `zip`, `sodium`, `ffi`, `grpc`, `intl`, `opcache`, `imap`, `apcu`, `igbinary`, `redis` | `redis` (phpredis) backs Symfony Messenger's Redis Streams transport (`symfony/redis-messenger`) |
| Composer | `composer:latest` | `/usr/bin/composer` |
| protoc | pinned `33.2` | `/usr/local/bin/protoc` (gRPC client gen); arch-matched release asset per `TARGETARCH` |
| whisper.cpp | `v1.7.4`, built from source | `/usr/local/bin/whisper`, `whisper-quantize`; compiled separately for each target arch |
| ffmpeg | `ffmpeg` + `libavcodec-extra59` | `/usr/bin/ffmpeg` |
| ImageMagick / Ghostscript / poppler-utils | bookworm packages | for PDF rasterization, image preprocessing |

---

## Supported architectures

Every push to `main` and every tag publishes **one manifest list covering both platforms** — there are no `-amd64` / `-arm64` tag suffixes. `docker pull` and `FROM` resolve the matching platform automatically:

| Platform | Typical hosts |
|----------|---------------|
| `linux/amd64` | production cluster nodes, GitHub-hosted runners, most CI |
| `linux/arm64` | Apple Silicon dev machines, AWS Graviton / Ampere nodes |

Pull requests build both platforms too, without pushing, so an arm64-only compile break is caught before merge.

### How CI builds the manifest list

Both platforms are built **natively, in parallel, on a runner of their own architecture** — there is no QEMU in the pipeline. Two of the build's steps compile C/C++ from source (whisper.cpp and the gRPC extension) and emulation made those dominate the wall-clock time of a release.

| Platform | Runner | Notes |
|----------|--------|-------|
| `linux/amd64` | `ubuntu-latest-m` | 16-core org larger runner (group *Default Larger Runners*, public repos enabled) |
| `linux/arm64` | `ubuntu-24.04-arm` | standard GitHub arm64 runner — free and unlimited for public repositories |

Because a per-arch job cannot push a shared tag without clobbering the other, the two jobs push **by digest only** (`push-by-digest=true`, no tag), hand their digest to the `merge` job as an artifact, and that job assembles the tagged manifest list with `docker buildx imagetools create`. The tag therefore appears in GHCR only once both architectures have succeeded. Layer cache is `type=gha` with a **per-arch scope**, so the two jobs don't evict each other's layers.

### Architecture-dependent parts of the build

Three pieces are resolved per platform rather than hardcoded to x86:

- **protoc** — the pinned `33.2` release asset is selected from `TARGETARCH` (BuildKit's `amd64` / `arm64`) and mapped onto protobuf's naming (`x86_64` / `aarch_64`). An unknown `TARGETARCH` fails the build loudly instead of silently installing the wrong binary.
- **whisper.cpp** — compiled from source in a separate builder stage for each target, with `GGML_NATIVE=OFF` so the toolchain doesn't emit `-mcpu=native`. That keeps the resulting binary portable across CPU generations of the same arch (and keeps an emulated local build working), at the cost of the most aggressive SIMD tuning.
- **`opcache.huge_code_pages`** — `1` on amd64. The arm64 image also installs `21-synaplan-arm64.ini`, which sets it to `0`. Huge pages drop Branch Target Identification landing pads, so a few percent of PHP starts on aarch64 die with `SIGILL`. The build checks the effective value and fails if the arch and the setting disagree.

Everything else — the FrankenPHP base, Debian packages, PHP extensions built by `install-php-extensions`, Composer — is already multi-arch upstream.

### Why `grpc` has its own builder stage

`grpc` is the most expensive extension in the image to build, and it used to sit in the same `RUN` layer as the apt packages and every other extension — so adding one Debian package or reordering that list recompiled it from scratch. It now builds in a dedicated `grpc-builder` stage and the final stage copies in just `grpc.so`:

- the compile is an independently cached unit that only re-runs when the FrankenPHP base image itself moves, and it runs in parallel with the whisper.cpp stage;
- the builder starts `FROM` the *same* FrankenPHP image as the final stage, so the `.so` matches its target's PHP API version, ZTS mode, arch and libc — the reason this must not be split into a separately versioned image or mounted at runtime;
- the final stage runs `php --ri grpc`, so an ABI mismatch after a base bump fails the build rather than the container.

pecl's `grpc` links its TLS and protobuf dependencies statically, so nothing extra has to be kept in the runtime image for it.

### Verifying what a tag contains

```bash
docker buildx imagetools inspect ghcr.io/metadist/synaplan-base-php:latest
```

Expect a manifest list with `linux/amd64` and `linux/arm64` entries. To pin one platform explicitly (e.g. reproducing a prod issue on an arm64 laptop):

```bash
docker pull --platform linux/amd64 ghcr.io/metadist/synaplan-base-php:latest
docker run --rm --platform linux/amd64 ghcr.io/metadist/synaplan-base-php:latest uname -m
```

### Building locally

A plain `docker build .` produces a single image for your host arch, which is what you usually want while iterating. To reproduce the CI matrix you need a Buildx builder plus QEMU for the foreign arch:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
docker buildx create --use --name synaplan-multiarch
docker buildx build --platform linux/amd64,linux/arm64 -t synaplan-base-php:dev .
```

Note that a multi-platform build can't be loaded into the local Docker image store — use `--push` to a registry, or build one platform at a time with `--load`. Locally, the foreign arch is emulated and therefore considerably slower, with the whisper.cpp and gRPC compiles dominating; CI avoids that entirely by building each arch on its own native runner (see [How CI builds the manifest list](#how-ci-builds-the-manifest-list)).

---

## PHP runtime tuning (the point of this image)

All tuning lives in `/usr/local/etc/php/conf.d/` as separate ini files so downstream images and operators can override one concern without forking the rest:

| File | Purpose | Headline values |
|------|---------|-----------------|
| `10-synaplan-runtime.ini` | uploads, memory, exec time, pcre.jit | `memory_limit=512M`, `upload_max_filesize=200M`, `post_max_size=220M`, `max_execution_time=300`, `pcre.jit=1` |
| `20-synaplan-opcache.ini` | OPcache + tracing JIT | `memory_consumption=384`, `max_accelerated_files=30000`, `interned_strings_buffer=32`, `jit=tracing`, `jit_buffer_size=128M`, `huge_code_pages=1` (amd64 only), `validate_timestamps=0` |
| `21-synaplan-arm64.ini` | arm64 OPcache override | `huge_code_pages=0`. Present only in the `linux/arm64` image; huge pages SIGILL a fraction of PHP starts on aarch64 with BTI |
| `25-synaplan-realpath.ini` | realpath cache | `realpath_cache_size=4096k`, `realpath_cache_ttl=600` |
| `27-synaplan-grpc.ini` | gRPC fork-safety | `grpc.enable_fork_support=1`, `grpc.poll_strategy=epoll1` |
| `28-synaplan-apcu.ini` | APCu in-process userland cache | `apc.shm_size=64M`, `apc.enable_cli=1` |
| `30-synaplan-errors.ini` | error reporting + scrubbing | errors -> `/dev/stderr`, `expose_php=Off`, `zend.exception_ignore_args=1` |
| `40-synaplan-security.ini` | runtime hardening | `allow_url_include=Off`, `enable_dl=Off`, hardened `session.*` cookie attrs, `session.upload_progress.enabled=0` + `fatal_error_backtraces=0` (CVE-2026-109619 and CVE-2026-129474 defence in depth) |

Sized for the **medium node profile**: ~8 cores, ~8GB RAM available to PHP, behind Cloudflare's 200MB body cap. See "Sizing for other profiles" below for tuning levers.

### Authentication note

The Synaplan API authenticates via `X-API-Key` bearer tokens (the `BAPIKEYS` table), **not** PHP sessions. Session module hardening in `40-synaplan-security.ini` is defense-in-depth for incidental session usage (Symfony flash messages, OIDC state cookies); it does not gate API auth.

---

## APP_ENV awareness

The image ships **production-grade defaults**. Setting `APP_ENV=dev` activates a single override file (`templates/synaplan-dev.ini` -> `99-synaplan-dev.ini`) that:

- enables `opcache.validate_timestamps=1` (live code reload)
- disables JIT (faster cache rebuilds, debugger-friendly)
- enables `display_errors`, `display_startup_errors`, `zend.assertions=1`
- enables `expose_php` (useful when poking the API directly)

Everything else stays prod-tuned even in dev. The dev override is the **only** APP_ENV-gated knob.

---

## FrankenPHP worker mode

For Symfony apps, FrankenPHP worker mode boots the kernel **once per worker process** and reuses it for every subsequent request. Typical 3-10x throughput improvement and p99 cut roughly in half versus classic SAPI mode.

Worker mode is **enabled by default when `APP_ENV=prod`** and disabled in dev. The configure shim materializes `/etc/caddy/synaplan-worker-mode.Caddyfile` from the bundled template; downstream Caddyfiles `import` it.

To opt out (e.g. while debugging a kernel-state bug):

```bash
FRANKENPHP_WORKER_ENABLED=0 docker compose up -d backend
```

Tunables (env vars on the container):

| Env var | Default | Purpose |
|---------|---------|---------|
| `FRANKENPHP_WORKER_NUM` | `16` | Number of worker processes (~2 per core on the medium profile) |
| `FRANKENPHP_WORKER_ENABLED` | unset (= on) | Set to `0` or `false` to fall back to classic SAPI |

Worker recycling (memory-leak mitigation) is handled by `runtime/frankenphp-symfony`'s `frankenphp_loop_max` option — default **500 requests per worker**, settable via the matching package option in `composer.json` extras or the `FRANKENPHP_LOOP_MAX` env var. The Caddyfile-level `max_requests` directive is not used because it isn't shipped in the `php8.5-bookworm` base yet.

The downstream Symfony app must:

1. Have `runtime/frankenphp-symfony: ^1.0` in `composer.json`.
2. Use the standard `public/index.php` Symfony Runtime entrypoint (no separate `worker.php` needed — `APP_RUNTIME=Runtime\FrankenPhpSymfony\Runtime` is set by the worker-mode Caddyfile snippet and selects worker behavior automatically).

---

## Runtime for multi-task (DAG) routing

Synaplan's [multi-task (DAG) routing](https://github.com/metadist/synaplan#multi-task-dag-routing) — an AI planner that decomposes a request into a directed acyclic graph of capability steps and executes them with live progress — leans directly on what this base image ships. Baking these in once means the planner, the DAG executor, and every capability runner behave identically in the open-source dev image and across the production cluster:

| DAG concern | What the image provides |
|-------------|-------------------------|
| **Fast planning + classification on every turn** | Worker mode (kernel booted once per process), `opcache` + tracing `jit`, `apcu` — the extra planner/sorter model round-trips don't pay a cold-boot tax |
| **Parallel media nodes** (image/video/audio rendered concurrently) | `pcntl` + a clean process model for the short-lived subprocesses the executor spawns, plus `ffmpeg`, `imagick`/Ghostscript/poppler and built-in `whisper.cpp` for the media steps themselves |
| **Calendar / document capability steps** | `intl`, `zip`, `gd` for `.ics` meeting files and Office-document generation |
| **Async fan-out & queues** | `redis` (phpredis) backing Symfony Messenger's Redis Streams transport |
| **gRPC model clients** | `grpc` with fork-safety (`27-synaplan-grpc.ini`) so worker processes stay stable |

None of this is DAG-specific code — it's the same runtime the rest of Synaplan uses — but multi-task routing is the workload that exercises all of it at once (several capabilities, some in parallel, within a single request), which is exactly what the medium-node defaults are sized for.

---

## Override surface (env vars at container runtime)

The `synaplan-php-configure` shim renders explicit env-var values into `/usr/local/etc/php/conf.d/99-synaplan-env.ini` on every startup. Variables that are **explicitly set** override the baked defaults; unset variables fall through to the ini files.

### Runtime / uploads

| Env var | Maps to | Default (baked) |
|---------|---------|-----------------|
| `PHP_MEMORY_LIMIT` | `memory_limit` | `512M` |
| `PHP_UPLOAD_MAX_FILESIZE` | `upload_max_filesize` | `200M` |
| `PHP_POST_MAX_SIZE` | `post_max_size` | `220M` |
| `PHP_MAX_FILE_UPLOADS` | `max_file_uploads` | `20` |
| `PHP_MAX_EXECUTION_TIME` | `max_execution_time` | `300` |
| `PHP_MAX_INPUT_TIME` | `max_input_time` | `300` |
| `PHP_MAX_INPUT_VARS` | `max_input_vars` | `5000` |
| `PHP_TIMEZONE` | `date.timezone` | `UTC` |
| `PHP_DISPLAY_ERRORS` | `display_errors` | `Off` (`On` in dev) |
| `PHP_ERROR_REPORTING` | `error_reporting` | (PHP default) |

### OPcache / JIT

| Env var | Maps to | Default (baked) |
|---------|---------|-----------------|
| `PHP_OPCACHE_MEMORY_CONSUMPTION` | `opcache.memory_consumption` | `384` |
| `PHP_OPCACHE_MAX_ACCELERATED_FILES` | `opcache.max_accelerated_files` | `30000` |
| `PHP_OPCACHE_INTERNED_STRINGS_BUFFER` | `opcache.interned_strings_buffer` | `32` |
| `PHP_OPCACHE_VALIDATE_TIMESTAMPS` | `opcache.validate_timestamps` | `0` (`1` in dev) |
| `PHP_OPCACHE_REVALIDATE_FREQ` | `opcache.revalidate_freq` | `0` (`2` in dev) |
| `PHP_OPCACHE_JIT` | `opcache.jit` | `tracing` (`disable` in dev) |
| `PHP_OPCACHE_JIT_BUFFER_SIZE` | `opcache.jit_buffer_size` | `128M` |
| `PHP_OPCACHE_PRELOAD` | `opcache.preload` | _unset_; opt in by pointing at a readable script (also sets `opcache.preload_user=www-data`) |

### Caches / APCu

| Env var | Maps to | Default (baked) |
|---------|---------|-----------------|
| `PHP_REALPATH_CACHE_SIZE` | `realpath_cache_size` | `4096k` |
| `PHP_REALPATH_CACHE_TTL` | `realpath_cache_ttl` | `600` |
| `PHP_APC_SHM_SIZE` | `apc.shm_size` | `64M` |
| `PHP_APC_ENABLED` | `apc.enabled` | `1` |

---

## Wiring it into a downstream image

Two integration points:

**1. Dockerfile** — derive from this image and don't bother re-writing PHP ini snippets:

```dockerfile
FROM ghcr.io/metadist/synaplan-base-php:<tag>
# ... your app ...
```

Because the base is a manifest list, this `FROM` resolves per build platform — a downstream image can go multi-arch itself just by passing `--platform linux/amd64,linux/arm64` to Buildx, with no change to the `FROM` line. If your app layers add architecture-dependent binaries of their own, select them from `TARGETARCH` the way the base does for protoc.

**2. Entrypoint** — call the configure shim before exec'ing FrankenPHP (or any other PHP entrypoint):

```bash
#!/usr/bin/env bash
set -euo pipefail

# Render env-var overrides + activate APP_ENV=dev / worker-mode snippets.
source /usr/local/bin/synaplan-php-configure

# ... your usual migrations / cache:warmup / etc. ...

exec frankenphp run --config /etc/caddy/Caddyfile
```

**3. Caddyfile** — to pick up worker mode in prod, add this `import` to the global block:

```caddyfile
{
    import /etc/caddy/synaplan-worker-mode.Caddyfile
    # ... your other global directives ...
}
```

The configure shim writes the worker-mode block in prod, and an empty stub in dev — so the `import` is always safe.

---

## Sizing for other profiles

The defaults assume **8c / 8GB available to PHP**. Two override examples:

### Small node (4c / 4GB)

```yaml
environment:
  PHP_OPCACHE_MEMORY_CONSUMPTION: "256"
  PHP_OPCACHE_JIT_BUFFER_SIZE: "64M"
  FRANKENPHP_WORKER_NUM: "8"
  PHP_APC_SHM_SIZE: "32M"
```

### Large node (16c / 16+GB)

```yaml
environment:
  PHP_OPCACHE_MEMORY_CONSUMPTION: "512"
  PHP_OPCACHE_JIT_BUFFER_SIZE: "256M"
  PHP_OPCACHE_INTERNED_STRINGS_BUFFER: "64"
  FRANKENPHP_WORKER_NUM: "32"
  PHP_APC_SHM_SIZE: "128M"
```

---

## Validation

Sanity-check inside a running container:

```bash
docker compose exec backend bash -lc '
    uname -m ; dpkg --print-architecture ;
    protoc --version ; whisper --help >/dev/null && echo "whisper ok" ;
    php -i | grep -E "(opcache|jit|apcu|igbinary|grpc|redis)" | head -40 ;
    php --ri opcache | head -25 ;
    php --ri apcu | head -10 ;
    php --ri redis | head -10 ;
    php -r "echo ini_get(\"upload_max_filesize\"), \"/\", ini_get(\"post_max_size\"), \"\n\";"
'
```

Expected: an arch matching the host (`x86_64`/`amd64` or `aarch64`/`arm64`), a working `protoc` and `whisper` for that arch, `opcache.memory_consumption => 384`, `opcache.jit_buffer_size => 128M`, `apcu` + `redis` present, `200M/220M`.

---

## Out of scope (intentional)

- **App-specific preload script** — base only ships the `PHP_OPCACHE_PRELOAD` hook; generating a preload script that lists the Symfony container is downstream/follow-up.
- **PHP-FPM tuning** — N/A, FrankenPHP doesn't use FPM.
- **Auto-detection of CPU count** — defaults are static for predictability; ops override per node.
- **Platforms beyond `linux/amd64` and `linux/arm64`** — no `arm/v7`, `386`, `riscv64` or Windows builds; the Dockerfile fails fast on an unrecognized `TARGETARCH` rather than guessing.
- **Arch-tuned whisper.cpp** — `GGML_NATIVE=OFF` trades per-CPU SIMD tuning for portability; a build optimized for one specific CPU model is a downstream concern.

---

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE) for upstream attributions (FrankenPHP, PHP, Caddy, whisper.cpp, Composer, etc.). The same files are also baked into the image at `/usr/local/share/synaplan-base-php/`.

```bash
# Inspect license + attributions inside the image:
docker run --rm ghcr.io/metadist/synaplan-base-php:latest \
    cat /usr/local/share/synaplan-base-php/LICENSE
docker run --rm ghcr.io/metadist/synaplan-base-php:latest \
    cat /usr/local/share/synaplan-base-php/NOTICE
```
