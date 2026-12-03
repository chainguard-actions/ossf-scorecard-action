<!-- markdownlint-disable -->

# Hardening Report: ossf--scorecard-action/v2.6.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ossf--scorecard-action/v2.6.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/ossf/scorecard-action:v2.6.0"`. Pin to ghcr.io/ossf/scorecard-action@sha256:<digest> # v2.6.0.

Locations:

- `action.yaml:76`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index ce4a340..f4d7617 100644
--- a/action.yaml
+++ b/action.yaml
@@ -70,4 +70,4 @@ branding:
 
 runs:
   using: "docker"
-  image: "docker://ghcr.io/ossf/scorecard-action:v2.6.0"
+  image: "docker://ghcr.io/ossf/scorecard-action:v2.6.0@sha256:7f092e5a4a363af001cca6cdb04f111e212173ba602336104394e7febc2c6e48"

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/ossf/scorecard-action:v2.6.0@sha256:7f092e5a4a363af001cca6cdb04f111e212173ba602336104394e7febc2c6e48 (digest verified via registry lookup, matches previous harden), keeping the docker:// scheme and the tag inline.

