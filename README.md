# Redlib patches

This is the build wrapper for my Redlib instance,
[redlib.tiekoetter.com](https://redlib.tiekoetter.com).

[Redlib](https://github.com/redlib-org/redlib) is a private front-end for
Reddit. This repository does not contain Redlib's source code itself. It pins
specific upstream versions, applies a small set of patches, and builds
container images from the result.

If you just want to browse Reddit through Redlib, visit the instance. If you
want to run these builds yourself, read on.

## Available builds

| Build | Source | Patches | Container image |
| --- | --- | --- | --- |
| Redlib | [redlib-org/redlib](https://github.com/redlib-org/redlib) | [`patches/`](patches/) (currently none) | `ghcr.io/tiekoetter/redlib-patches:latest` |
| Nachtalb | [Nachtalb/redlib](https://github.com/Nachtalb/redlib) | [`patches-nachtalb/`](patches-nachtalb/) | `ghcr.io/tiekoetter/redlib-patches:nachtalb` |
| mv12star | [mv12star/redlib](https://codeberg.org/mv12star/redlib) | [`patches-mv12star/`](patches-mv12star/) | `ghcr.io/tiekoetter/redlib-patches:mv12star` |

### What the patches change

The Nachtalb and mv12star builds are patched to reach Reddit through Fastly's
dual-stack (IPv4 and IPv6) DNS name. Only the DNS lookup changes: requests still
use `www.reddit.com` for TLS and the HTTP `Host` header, and the forks' own
RedGifs DNS handling is preserved.

The pinned upstream Redlib version already includes this change, along with
percent-encoding for anonymous thread and comment requests, so it needs no
patch.

## Run a prebuilt image

The images are built for `linux/amd64` and listen on port 8080:

```sh
docker run --rm -p 8080:8080 ghcr.io/tiekoetter/redlib-patches:latest
```

Then open <http://localhost:8080>. Replace `latest` with `nachtalb` or
`mv12star` to run one of the forks.

See the [Redlib documentation](https://github.com/redlib-org/redlib#readme) for
configuration options.

## Build it yourself

Clone the repository together with its submodules:

```sh
git clone --recurse-submodules https://github.com/tiekoetter/redlib-patches.git
cd redlib-patches
```

Then run the script for the build you want. Each script applies the patches,
builds, and resets the submodule afterwards.

| Build | Binary (requires Rust) | Container image (requires Docker) |
| --- | --- | --- |
| Redlib | `./scripts/build.sh` | `./scripts/build-container-image.sh` |
| Nachtalb | `./scripts/build-nachtalb.sh` | `./scripts/build-container-image-nachtalb.sh` |
| mv12star | `./scripts/build-mv12star.sh` | `./scripts/build-container-image-mv12star.sh` |

Binaries are placed in the repository root as `redlib-bin`,
`redlib-nachtalb-bin`, or `redlib-mv12star-bin`.

Container images are tagged `redlib-patches:latest`, `redlib-nachtalb:latest`,
or `redlib-mv12star:latest`. Pass a different name as the first argument to
change that:

```sh
./scripts/build-container-image.sh my-redlib:latest
```

## Maintaining the patches

Each build has its own submodule and ordered patch series. The scripts below
use `redlib` and `patches` by default; pass the names from this table to work on
a fork.

| Build | Submodule | Patch directory |
| --- | --- | --- |
| Redlib | `redlib` | `patches` |
| Nachtalb | `redlib-nachtalb` | `patches-nachtalb` |
| mv12star | `redlib-mv12star` | `patches-mv12star` |

| Script | What it does |
| --- | --- |
| `./scripts/apply-patches.sh [submodule] [patches]` | Applies the patch series to the submodule. |
| `./scripts/format-patches.sh [submodule] [patches]` | Replaces the patch series with one patch per local commit in the submodule. |
| `./scripts/reset-redlib.sh [submodule]` | Resets the submodule to its pinned commit. |

> [!WARNING]
> `reset-redlib.sh` discards local commits and changes to tracked files in the
> submodule. Build artifacts and other untracked files are kept.

For example, to change the Nachtalb patches:

1. Start from a clean submodule and apply the existing patches:

   ```sh
   ./scripts/reset-redlib.sh redlib-nachtalb
   git -C redlib-nachtalb switch --detach
   ./scripts/apply-patches.sh redlib-nachtalb patches-nachtalb
   ```

2. Edit the files in `redlib-nachtalb` and commit your changes there.

3. Regenerate the patch series, then reset the submodule so it can be built:

   ```sh
   ./scripts/format-patches.sh redlib-nachtalb patches-nachtalb
   ./scripts/reset-redlib.sh redlib-nachtalb
   ```

If there are no existing patches, `apply-patches.sh` simply does nothing.

## Automation

- **Upstream updates:** A daily workflow checks each upstream branch. When one
  has moved, it opens or refreshes a pull request, checks that the patches still
  apply, and starts a test build without publishing it. That build is started
  separately because pull requests created with `GITHUB_TOKEN` do not trigger
  pull request workflows.
- **Builds:** Pull requests and pushes to `main` only build the affected
  versions. Shared changes and version tags build all of them. Pull request
  builds are never published.
- **Manual builds:** These build and publish everything by default, but you can
  select a single version or turn off publishing.

The Redlib image uses upstream's `Dockerfile.alpine` because the default
`Dockerfile` downloads a prebuilt release, which would not include any patches.
The forks use their `Dockerfile.distroless`.

## License

Redlib is licensed under the GNU Affero General Public License v3.0. See
[`LICENSE`](LICENSE).
