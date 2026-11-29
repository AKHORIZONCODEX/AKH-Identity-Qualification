# Synthetic OIDC claim observation

This repository is intended only to observe public identity claims from a manually initiated GitHub-hosted workflow. It contains no application source or cloud account identifiers, credentials, customer data, deployment steps, or cloud trust configuration.

The workflow uses a synthetic audience under example.invalid, has no checkout, no third-party actions, no package installs, and no artifact uploads. It requests an ephemeral identity token directly over HTTPS and emits only a fixed allowlist of public claim values. It does not print or persist the token. Its check is a TLS issuer observation, not an independent JWT signature attestation, an authorization decision, or evidence of independent human review.

Before any workflow run, establish and verify the `oidc-qualification` environment and branch protection for `main`, prohibit administrator bypass where supported, require approval from a real eligible reviewer, prevent self-review, and explicitly approve the exact workflow commit. If these controls cannot be satisfied, do not run. No cloud trust or deployment is authorized by this repository.

The runner label is fixed to Ubuntu 24.04; the hosted runner image itself is provider-managed and mutable. There are no external action/package revisions to pin. A later cloud audience or relying-party validation requires a separate approval and qualification.
