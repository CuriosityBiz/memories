---
layout: "2"
key: "1b6d6ff7c437eaadbeed3aab51c75cf1415c7fadf978db89bc1cf58a3b7c5294"
project: "mem-core"
topic: "mem-core-sharded-index"
category: "sync"
subcategory: "invariants"
source_uri: "decision"
span: "0-0"
importance: "1.0"
---

[decision] mem-core W5 sharded-index invariants set by the coordinator: (1) every shard part and the thin root go through the same temp+fsync+replace path and .cluster-tmp- apply sweeps as the planned index change, and apply skips identical bytes; (2) guard.scan runs over each shard part's bytes AND its path before staging, and a secret holds the whole index (all parts), reported by part name — never push a partially-scanned index; (3) sharding is a pure function of the page rows, shard boundary by home project, part ordering alphabetical by project, and the root and parts are clock-free; (4) each part must be under 64 KiB — if one project's part exceeds the cap that is a compile-data error and the whole index is left unplanned (pending, logged by count).
