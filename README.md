# NEXTAOSP

### Initialize (Slim / Shallow + Partial Clone)

We recommend using the `NEXTAOSP/git-repo` fork so that retrying an incomplete shallow fetch does not fall back to fetching full git history.

```bash
repo init \
    --repo-url=https://github.com/NEXTAOSP/git-repo.git \
    --repo-branch=main \
    --no-repo-verify \
    -u https://github.com/NEXTAOSP/manifest.git \
    -b 17 \
    --depth=1 \
    --partial-clone \
    --clone-filter=blob:none \
    --git-lfs
```

If you need full git history locally (larger disk usage), omit `--depth=1`:

```bash
repo init \
    --repo-url=https://github.com/NEXTAOSP/git-repo.git \
    --repo-branch=main \
    --no-repo-verify \
    -u https://github.com/NEXTAOSP/manifest.git \
    -b 17 \
    --partial-clone \
    --clone-filter=blob:none \
    --git-lfs
```

### Sync

```bash
repo sync -c -j$(nproc --all) --force-sync --force-checkout --no-clone-bundle --no-tags --optimized-fetch --prune
```

### Build

```bash
. build/envsetup.sh
brunch <device>
```
