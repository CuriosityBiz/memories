---
layout: "2"
key: "7cf1db3894e8b5fabba7ee3a8c3a1fe3b8e30bc1aefe59992fc0e065e71f6b9e"
project: "mem-core"
topic: "mem-core-test-fixtures"
category: "testing"
subcategory: "fixtures"
source_uri: "ops-fact"
span: "0-0"
importance: "1.0"
---

[ops-fact] mem-core test-fixture traps: routing tests need at least one memory row because `k = len(memories)` short-circuits to k=0 otherwise; and atom ids used to exercise hex-token grounding must be digit-free, because `_NUMBER_TOKEN_RE` (`\d{2,}`) fires before the hex branch. Also, seeding helpers must not use `closing(sqlite3.connect(...))`, which closes without commit and rolls back inserts.
