# The List Edge Colouring Conjecture Holds When Incident Lists Share at Most Two Colours

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2027-01-01)  
**Permanent record:** https://mathpreprints.org/NDVBJ.WGNPQ  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25862403  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25862402

## Abstract

We prove that for every integer k ≥ 4, every finite loopless multigraph of maximum degree at most k admits a proper edge colouring from fixed edge lists of size at least k whenever any two distinct incident edges (including parallel edges) share at most two listed colours. No ordinary proper k-edge colouring is assumed, so the conclusion holds even when the ordinary chromatic index exceeds k. In addition, for every positive integer k ≥ 1, every finite loopless multigraph admitting an ordinary proper k-edge colouring—and, at k = 3, every finite loopless multigraph of maximum degree at most 3 having a matching covering all degree-3 vertices—admits a proper colouring from fixed lists of size at least k under the same pairwise intersection bound of at most two colours. Our proof is algebraic and entirely by hand, expanding a weighted product of vertex determinants over a rational function field and prescribing rows via Lovett's polynomial independence theorem. Two general mechanisms drive the argument: successive row forcing, in which varying local interpolation depths force one directed factor at a time using only moments on edges still present, and rank-one pairing, which factors residual extra-edge bilinear forms into products of leading polynomial coefficients at odd degrees without requiring a covering matching. Small degrees are resolved using Hall's theorem, Tutte's perfect matching theorem, and variable edge-weight perturbations at k = 4 and k = 5 that separate opposing cycle orientations. The pairwise list-intersection restriction is retained throughout; the unrestricted list edge colouring conjecture remains open.

## Contents

- `paper/list_edge_colouring_two_common_colours_v1.pdf`: the paper (v1, 18 pages).
- `paper/list_edge_colouring_two_common_colours_v1.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2027-01-01 09:10:06 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982605** (`2027-01-01 09:34:01 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
