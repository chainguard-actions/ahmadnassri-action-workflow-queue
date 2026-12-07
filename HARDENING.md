<!-- markdownlint-disable -->

# Hardening Report: ahmadnassri--action-workflow-queue/v1.1.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ahmadnassri--action-workflow-queue/v1.1.4** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml runs.image refers to a Docker image by a changeable tag instead of a SHA digest: `image: docker://ghcr.io/ahmadnassri/action-workflow-queue:1.1.4`. Pin it to the digest, e.g. `docker://ghcr.io/ahmadnassri/action-workflow-queue@sha256:<digest> # 1.1.4`.

Locations:

- `action.yml:23`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 97a7235..ee637f0 100644
--- a/action.yml
+++ b/action.yml
@@ -20,4 +20,4 @@ inputs:
 
 runs:
   using: docker
-  image: docker://ghcr.io/ahmadnassri/action-workflow-queue:1.1.4
+  image: docker://ghcr.io/ahmadnassri/action-workflow-queue:1.1.4@sha256:35e3262089d67eeddfd965a6d921b73b6526a53b045ce22243a404fe56251eed

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/ahmadnassri/action-workflow-queue:1.1.4@sha256:35e3262089d67eeddfd965a6d921b73b6526a53b045ce22243a404fe56251eed (digest resolved via registry, matches prior harden), keeping docker:// scheme and inline tag.

