<!-- markdownlint-disable -->

# Hardening Report: ossf--scorecard-action/v2.4.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ossf--scorecard-action/v2.4.4** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yaml is a Docker action whose runs.image uses a tag that can be changed instead of a SHA digest: `image: "docker://ghcr.io/ossf/scorecard-action:v2.4.4"`. Pin it to a digest instead, e.g. `docker://ghcr.io/ossf/scorecard-action@sha256:<digest> # v2.4.4`.

Locations:

- `action.yaml:62`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index 048b824..04ea661 100644
--- a/action.yaml
+++ b/action.yaml
@@ -58,4 +58,4 @@ branding:
 
 runs:
   using: "docker"
-  image: "docker://ghcr.io/ossf/scorecard-action:v2.4.4"
+  image: "docker://ghcr.io/ossf/scorecard-action:v2.4.4@sha256:ae5104dd3cc28466ebeb11144354be4cac4b7ff829654f9fab89021d71c46670"

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/ossf/scorecard-action:v2.4.4@sha256:ae5104dd3cc28466ebeb11144354be4cac4b7ff829654f9fab89021d71c46670 (digest resolved via registry, matches prior harden), keeping docker:// scheme and inline tag.

