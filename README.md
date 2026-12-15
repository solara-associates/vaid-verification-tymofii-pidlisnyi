# VAID / Agent Passport System interoperability

An independent verifier interoperability record between
[VAID](https://github.com/solara-associates/vaid)'s A2A extension
(`docs/a2a/v1/extension.md`) and **Tymofii Pidlisnyi**'s (GitHub: `aeoess`)
**Agent Passport System**, a clean-room verifier built from VAID's A2A
extension spec text, not from VAID's own code.

## What this is, and isn't

- **Is**: a clean-room run of VAID's A2A extension test vectors 01 through
  06, by a verifier written independently from the spec, importing nothing
  from VAID.
- **Isn't, for vectors 07 through 12**: those vectors came from Agent
  Passport System's own proposals and report, so the results on them are
  the author's own runs, not independent checks.
- **Doesn't cover**: `sig_version` 4, or vectors 13 through 18 (added to the
  VAID repository after this run, for unrelated forward-compatibility and
  verification-order cases — see the vectors' own README).

These scope limits are the terms Tymofii Pidlisnyi agreed to when this
result was recorded ([a2aproject/A2A#2028, issuecomment-6148659932](https://github.com/a2aproject/A2A/issues/2028#issuecomment-6148659932)),
and are restated here rather than widened.

## Vector version notice

The results below were obtained against the `sig_version` 3 vectors as
they existed before 12 October 2026. On that date, VAID's
`docs/a2a/v1/vectors` were regenerated from `sig_version` 3 to
`sig_version` 4 (`vaid` commit `7611e97`). The files now in
[`vectors/`](vectors/) in this repository are copies of that
regenerated `sig_version` 4 set, not the `sig_version` 3 bytes this
result was run against.

The historical result below is unchanged and still valid: it verified
real `sig_version` 3 vectors at the time. It does not cover
`sig_version` 4. The original `sig_version` 3 vectors are recoverable
from the VAID repository at the commit before the regeneration,
[`0a587fe`](https://github.com/solara-associates/vaid/tree/0a587fe/docs/a2a/v1/vectors).

## Result

12/12 on the `sig_version` 3 vector set (VAID A2A extension 0.1.1), of
which vectors 01-06 are the independent clean-room result and 07-12 are
the author's own report.

Report: [Agent-Authority-Conformance/aps-conformance-suite @ `1a25e5f`](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/tree/1a25e5fc4b002c1eaec46db4cfd9e36822a8cac4/interop/vaid-a2a-0.1.1-cleanroom-ca6077a2)

Discussion thread: [a2aproject/A2A#2028](https://github.com/a2aproject/A2A/issues/2028#issuecomment-6148659932)

## Contents

- [`extension.md`](extension.md) — the VAID A2A extension specification
  (`docs/a2a/v1/extension.md` from the VAID repository) that Agent Passport
  System's verifier was built against.
- [`vectors/`](vectors/) — the 12 `sig_version` 3 test vectors
  (`01`-`12`), their generator (`generate_vectors.py`), and the vectors'
  own `README.md`, which documents the error-code vocabulary, the test
  keys, and every outside implementation that has reproduced or
  independently checked this set (this repository covers one row of that
  table).

## A related contribution, same reporter

Tymofii Pidlisnyi also reported a real security defect in VAID's A2A
reference verifier, a trust-domain binding gap tracked as
[GHSA-hfjh-v2x2-r58v](https://github.com/solara-associates/vaid/security/advisories/GHSA-hfjh-v2x2-r58v)
and fixed on `vaid-a2a`. Vector `12` in this set
(`12-trust-domain-not-bound-to-signing-key.json`) is the regression test
for that fix. It is noted here for context; it is not itself an
independent-verifier result, since the fix and its test were written on
the VAID side.

## Links

- Agent Passport System: [a2aproject/A2A#2028](https://github.com/a2aproject/A2A/issues/2028)
- The VAID standard: [github.com/solara-associates/vaid](https://github.com/solara-associates/vaid)

## License

Apache-2.0, matching the VAID repository. See [`LICENSE`](LICENSE).
