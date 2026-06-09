# EloquentDB

A unified, high-performance distributed database that combines the Redis-compatible [EloqKV](https://github.com/eloqdata/eloqkv) and MySQL-compatible [EloqSQL](https://github.com/eloqdata/eloqsql) engines into a single `eloqdb` binary, both powered by EloqData's [Data Substrate](https://github.com/eloqdata/tx_service).

---

## Overview

EloquentDB lets you run both a Redis-compatible key-value interface and a MySQL-compatible SQL interface against the same transactional storage engine in one process — sharing WAL, tiered storage, and distributed transaction support across both APIs.

---

## Build from Source

### System prerequisites (Ubuntu 24.04)

```bash
sudo apt install -y \
    git build-essential cmake ninja-build pkg-config python3 python3-venv \
    bison flex libssl-dev zlib1g-dev libgflags-dev libleveldb-dev \
    libsnappy-dev liblz4-dev libzstd-dev libbz2-dev libcurl4-openssl-dev \
    libjsoncpp-dev liburing-dev
```

### Build

```bash
git clone https://github.com/eloqdata/eloquentdb.git
cd eloquentdb
chmod +x build.sh
./build.sh
```

`build.sh` handles everything automatically:

1. Clones [eloq_build_env](https://github.com/ltzhang/eloq_build_env) as a sibling directory (the shared build environment — built once, reused by all Eloq products)
2. Builds all shared dependencies into `../eloq_build_env/install/` (~30–60 min on first run; subsequent runs skip cached steps)
3. Clones eloqkv and eloqsql as siblings if not already present
4. Builds the unified `eloqdb` binary linking both engines

The compiled binary is at `../eloq_build_env/install/bin/eloqdb`.

### Re-building after code changes

```bash
cd eloquentdb
./build.sh    # deps and substrate are cached — only EloquentDB is rebuilt
```

### Custom eloq_build_env location

If `eloq_build_env` lives somewhere other than a sibling directory:

```bash
# Option 1: env var
export ELOQ_BUILD_ENV=/path/to/eloq_build_env
./build.sh

# Option 2: symlink (add eloq_env to .gitignore)
ln -s /path/to/eloq_build_env eloq_env
./build.sh
```

---

## See Also

- [EloqKV](https://github.com/eloqdata/eloqkv) — Redis-compatible engine
- [EloqSQL](https://github.com/eloqdata/eloqsql) — MySQL-compatible engine
- [Data Substrate](https://github.com/eloqdata/tx_service) — shared transactional core
- [EloqData website](https://www.eloqdata.com)
