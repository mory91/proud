# GitHub Credentials

Gate live GitHub scenes behind validated, reusable authentication. When no usable token is available, a centered two-pane Proud page explains the missing credential and provides a focused, one-line token prompt directly below it. Tokens are masked while typed in that page; command-line input is never used. Invalid tokens show an actionable error in the same page and clear the rejected value. A successful token is validated against the configured repository, saved with owner-only permissions, cached for later scenes in the current Neovim session, and reused on later launches.

`:Proud auth` explicitly clears the cached login and opens the existing masked prompt without resolving configured, environment, stored, or helper credentials. It validates the entered replacement against the repository before saving and rebuilding the session provider. Rejection and cancellation preserve the saved credential. Repeating the command focuses the existing prompt; a validation response arriving after the prompt closes cannot save or activate a token.

The credential modal and masked input use neutral outlines and opaque panel backgrounds, including when unfocused or global window blending is enabled. The redundant Proud title and floating Token label are omitted, avoiding text overlapping borders.

## Related Code

- `feature.lua` resolves, validates, securely persists, and prompts for GitHub tokens.
- `tests/unit_spec.lua` verifies normalization, precedence, secure persistence, error handling, and reuse.
- `tests/e2e_spec.lua` verifies the centered modal and keyboard workflow in Neovim.
- `bench/benchmark.lua` covers modal rendering for 100 validation errors.
- `tests/memory_leak_spec.lua` verifies repeated real-screen open/close lifecycle remains within the feature's memory and resource SLA.
