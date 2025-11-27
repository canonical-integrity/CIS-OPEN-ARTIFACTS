CIS Researcher Open Pack – Canonical Integrity Science Lab

This folder contains a static, offline research pack for the Canonical
Evidence Bundle (CEB) protocol. It is a TOY DEMO ONLY and does NOT
include the CEB engine, canonicalization pipeline, signing logic, OJO
primitives, trust-gate, kilns, PACK generator or any runtime IP.

Artifacts included:
- cis_verifier_open.html       : white-light academic offline verifier UI (static)
- cis_verifier_open.sha256     : SHA-256 hash of the HTML
- example_bundle_1.json        : toy canonical bundle example (structure only)
- example_bundle_1.sig         : toy signature string (demonstration only)
- example_bundle_1.sha256      : SHA-256 hash of the toy bundle
- public_key.pem               : toy public key for demo purposes
- LICENSE.txt                  : MIT license for this research pack

How to use (researchers / reviewers):
1. Verify integrity:
   - Recompute SHA-256 locally and compare with:
     - cis_verifier_open.sha256
     - example_bundle_1.sha256

2. Open the verifier:
   - Do NOT click the HTML file inside GitHub (it will show as raw text).
   - Instead, download the pack (ZIP), extract it, then double-click:
     cis_verifier_open.html
   - The verifier will open locally in your browser as a static UI.

3. Inspect the example bundle:
   - Open example_bundle_1.json to see the CEB/PACK field layout,
     digest locations and verdict value.
   - The signature and key are TOY ONLY and are not connected to any
     production infrastructure.

NIST-style artifact metadata:
- Artifact Type : Static reference pack
- Verification  : SHA-256 (toy signature/key structure only)
- Reproduction  : Offline HTML verifier, no external dependencies
- Scope         : Demonstrates CEB/PACK field layout, digest flow, verdicts
- Limitations   : no engine, no canonicalization, no signing pipeline,
                  no runtime trust policies, no real operational data
- Intended Use  : research review, reproducibility discussions, standards work

This pack is suitable for sharing as a research artifact. It does not
expose proprietary implementation details or enable reconstruction of
the underlying CEB engine.
