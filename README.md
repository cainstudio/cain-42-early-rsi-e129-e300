# cain-42-early-rsi-e129-e300

**CAIN-42 is an AGI–RSI superorganism on a Byzantine trust fabric. It doesn't read prompts; it gates actions.**
Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

The early RSI programme: E129 compounding through E300 certificates and exact identification.

**147 OMEGA-sealed evidence bundles.** Each is preregistered and signed (Ed25519 manifest, per-file SHA-256, Merkle root) and ships a standalone offline verifier that imports no CAIN code. Positive, partial and negative results are published alike.


Engine source is withheld (FIRME AI CORPORATION IP). Verification is record-level. Seals: [cain-42-verifier-kits](https://github.com/cainstudio/cain-42-verifier-kits).


## Audit it yourself

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-early-rsi-e129-e300 && cd cain-42-early-rsi-e129-e300
python3 -m venv v && v/bin/pip install -r requirements-audit.txt
v/bin/python verify_all.py --full        # run every bundle's verifier (can take several minutes)
v/bin/python verify_all.py               # quick: integrity checks; a skipped verifier shows as PARTIAL, not PASS
```

For each bundle, `verify_all.py` checks the OMEGA seal's Ed25519 signature, recomputes the Merkle root inside that seal, hashes every file, compares all names and bytes with a signed content ledger, and runs the bundle's own verifier on a clean copy. Exit code 0 means every bundle passed; 1 means a check failed; 2 means something was not checked.

**Our own full run: 142 of 147 PASS, 2 FAIL, 0 PARTIAL, 3 UNSUPPORTED, 0 BLOCKED** (`REFERENCE_RESULTS.json`).

| Not a PASS | State | Why |
|---|---|---|
| `e145-mass-scale-research-2026-11-22` | UNSUPPORTED | no_verifier |
| `e146-rsi-acceptance-fix-2026-11-22` | UNSUPPORTED | no_verifier |
| `e147-diagnosing-proposer-2026-11-22` | UNSUPPORTED | no_verifier |
| `e165-self-improver-breakthrough-2026-11-24` | FAIL | candidate source diffs are withheld from the public copy (IP); the bundle verifier requires them |
| `e295-complete-version-space-2026-11-25` | FAIL | study WITHDRAWN before publication (unsound candidate filter); kept as a record, not cited as evidence |

PASS means the published records are intact and internally consistent. It does not re-run the experiments and is not a third-party review: the seals, ledger, verifiers and this script all come from CAIN-42.

**Correction, 2026-12-07:** kit 1 counted skipped verifiers as passes, did not check seal signatures and did not fail on a root mismatch. Kit 2 fixes this. The earlier results are superseded.

| Bundle | OMEGA seal | Sealed |
|---|---|---|
| [`e247-representation-escape-2026-12-01`](bundles/e247-representation-escape-2026-12-01/) | OMEGA-000001527 | 2026-12-01 |
| [`e135-real-tier12-2026-12-01`](bundles/e135-real-tier12-2026-12-01/) | OMEGA-000001335 | 2026-12-01 |
| [`e337-whole-class-certificate-2026-11-26`](bundles/e337-whole-class-certificate-2026-11-26/) | OMEGA-000000323 | 2026-11-26 |
| [`e339-cost-of-trust-2026-11-26`](bundles/e339-cost-of-trust-2026-11-26/) | OMEGA-000000314 | 2026-11-26 |
| [`e338-repeated-partitions-2026-11-26`](bundles/e338-repeated-partitions-2026-11-26/) | OMEGA-000000313 | 2026-11-26 |
| [`e335-pre-purchase-verification-2026-11-26`](bundles/e335-pre-purchase-verification-2026-11-26/) | OMEGA-000000312 | 2026-11-26 |
| [`e336-pooled-audit-2026-11-26`](bundles/e336-pooled-audit-2026-11-26/) | OMEGA-000000311 | 2026-11-26 |
| [`e333-transition-closure-2026-11-25`](bundles/e333-transition-closure-2026-11-25/) | OMEGA-000000309 | 2026-11-25 |
| [`e334-buying-disjointness-2026-11-25`](bundles/e334-buying-disjointness-2026-11-25/) | OMEGA-000000308 | 2026-11-25 |
| [`e333-audit-budget-2026-11-25`](bundles/e333-audit-budget-2026-11-25/) | OMEGA-000000304 | 2026-11-25 |
| [`e332-sequential-certificate-2026-11-25`](bundles/e332-sequential-certificate-2026-11-25/) | OMEGA-000000300 | 2026-11-25 |
| [`e326-fallible-verifier-2026-11-25`](bundles/e326-fallible-verifier-2026-11-25/) | OMEGA-000000291 | 2026-11-25 |
| [`e322-anchor-completeness-2026-11-25`](bundles/e322-anchor-completeness-2026-11-25/) | OMEGA-000000289 | 2026-11-25 |
| [`e325-top-stack-normalized-2026-11-25`](bundles/e325-top-stack-normalized-2026-11-25/) | OMEGA-000000288 | 2026-11-25 |
| [`e324-fractional-hitting-2026-11-25`](bundles/e324-fractional-hitting-2026-11-25/) | OMEGA-000000286 | 2026-11-25 |
| [`e318-disjoint-cap-2026-11-25`](bundles/e318-disjoint-cap-2026-11-25/) | OMEGA-000000283 | 2026-11-25 |
| [`e321-threshold-selection-2026-11-25`](bundles/e321-threshold-selection-2026-11-25/) | OMEGA-000000282 | 2026-11-25 |
| [`e314-unanimity-verified-2026-11-25`](bundles/e314-unanimity-verified-2026-11-25/) | OMEGA-000000281 | 2026-11-25 |
| [`e317-hitting-number-2026-11-25`](bundles/e317-hitting-number-2026-11-25/) | OMEGA-000000280 | 2026-11-25 |
| [`e320-deferred-anchor-allocation-2026-11-25`](bundles/e320-deferred-anchor-allocation-2026-11-25/) | OMEGA-000000279 | 2026-11-25 |
| [`e313-escalation-ladder-2026-11-25`](bundles/e313-escalation-ladder-2026-11-25/) | OMEGA-000000278 | 2026-11-25 |
| [`e316-certificate-redundancy-2026-11-25`](bundles/e316-certificate-redundancy-2026-11-25/) | OMEGA-000000277 | 2026-11-25 |
| [`e312-corruption-budget-2026-11-25`](bundles/e312-corruption-budget-2026-11-25/) | OMEGA-000000275 | 2026-11-25 |
| [`e309-cross-rule-resolution-2026-11-25`](bundles/e309-cross-rule-resolution-2026-11-25/) | OMEGA-000000274 | 2026-11-25 |
| [`e308-anchor-budget-scheduling-2026-11-25`](bundles/e308-anchor-budget-scheduling-2026-11-25/) | OMEGA-000000273 | 2026-11-25 |
| [`e311-audit-correlation-2026-11-25`](bundles/e311-audit-correlation-2026-11-25/) | OMEGA-000000272 | 2026-11-25 |
| [`e310-fallible-auditor-2026-11-25`](bundles/e310-fallible-auditor-2026-11-25/) | OMEGA-000000271 | 2026-11-25 |
| [`e306-certificate-identification-2026-11-25`](bundles/e306-certificate-identification-2026-11-25/) | OMEGA-000000270 | 2026-11-25 |
| [`e307-verification-budgeted-anchoring-2026-11-25`](bundles/e307-verification-budgeted-anchoring-2026-11-25/) | OMEGA-000000268 | 2026-11-25 |
| [`e305-rule-consensus-2026-11-25`](bundles/e305-rule-consensus-2026-11-25/) | OMEGA-000000266 | 2026-11-25 |
| [`e303-warm-start-pinning-2026-11-25`](bundles/e303-warm-start-pinning-2026-11-25/) | OMEGA-000000265 | 2026-11-25 |
| [`e301-adaptive-decoy-pinning-2026-11-25`](bundles/e301-adaptive-decoy-pinning-2026-11-25/) | OMEGA-000000264 | 2026-11-25 |
| [`e302-cross-panel-2026-11-25`](bundles/e302-cross-panel-2026-11-25/) | OMEGA-000000263 | 2026-11-25 |
| [`e299-trust-boundary-2026-11-25`](bundles/e299-trust-boundary-2026-11-25/) | OMEGA-000000261 | 2026-11-25 |
| [`e298-pinning-depth-2026-11-25`](bundles/e298-pinning-depth-2026-11-25/) | OMEGA-000000259 | 2026-11-25 |
| [`e298-index-v5-2026-11-25`](bundles/e298-index-v5-2026-11-25/) | OMEGA-000000258 | 2026-11-25 |
| [`e295-complete-version-space-2026-11-25`](bundles/e295-complete-version-space-2026-11-25/) | OMEGA-000000256 | 2026-11-25 |
| [`e296-hypothesis-pinning-2026-11-25`](bundles/e296-hypothesis-pinning-2026-11-25/) | OMEGA-000000255 | 2026-11-25 |
| [`e297-claim-audit-2026-11-25`](bundles/e297-claim-audit-2026-11-25/) | OMEGA-000000254 | 2026-11-25 |
| [`e295-index-v4-2026-11-25`](bundles/e295-index-v4-2026-11-25/) | OMEGA-000000253 | 2026-11-25 |
| [`e280-frontier-benchmarks-2026-11-25`](bundles/e280-frontier-benchmarks-2026-11-25/) | OMEGA-000000252 | 2026-11-25 |
| [`e288-audit-scales-2026-11-25`](bundles/e288-audit-scales-2026-11-25/) | OMEGA-000000251 | 2026-11-25 |
| [`e294-correlated-crosschecks-2026-11-25`](bundles/e294-correlated-crosschecks-2026-11-25/) | OMEGA-000000249 | 2026-11-25 |
| [`e293-quorum-threshold-2026-11-25`](bundles/e293-quorum-threshold-2026-11-25/) | OMEGA-000000248 | 2026-11-25 |
| [`e292-crosscheck-2026-11-25`](bundles/e292-crosscheck-2026-11-25/) | OMEGA-000000247 | 2026-11-25 |
| [`e291-correlated-anchors-2026-11-25`](bundles/e291-correlated-anchors-2026-11-25/) | OMEGA-000000246 | 2026-11-25 |
| [`e290-escalation-strength-2026-11-25`](bundles/e290-escalation-strength-2026-11-25/) | OMEGA-000000245 | 2026-11-25 |
| [`e289-boundary-cascade-2026-11-25`](bundles/e289-boundary-cascade-2026-11-25/) | OMEGA-000000244 | 2026-11-25 |
| [`e287-adaptive-collusion-2026-11-25`](bundles/e287-adaptive-collusion-2026-11-25/) | OMEGA-000000243 | 2026-11-25 |
| [`e286-audit-strength-2026-11-25`](bundles/e286-audit-strength-2026-11-25/) | OMEGA-000000241 | 2026-11-25 |
| [`e285-dedup-cross-audit-2026-11-25`](bundles/e285-dedup-cross-audit-2026-11-25/) | OMEGA-000000240 | 2026-11-25 |
| [`e284-cross-panel-audit-2026-11-25`](bundles/e284-cross-panel-audit-2026-11-25/) | OMEGA-000000238 | 2026-11-25 |
| [`e283-audit-gated-2026-11-25`](bundles/e283-audit-gated-2026-11-25/) | OMEGA-000000237 | 2026-11-25 |
| [`e282-four-oracle-2026-11-25`](bundles/e282-four-oracle-2026-11-25/) | OMEGA-000000236 | 2026-11-25 |
| [`e281-byzantine-oracle-2026-11-25`](bundles/e281-byzantine-oracle-2026-11-25/) | OMEGA-000000235 | 2026-11-25 |
| [`e275-model-prior-2026-11-25`](bundles/e275-model-prior-2026-11-25/) | OMEGA-000000234 | 2026-11-25 |
| [`e274-model-repair-scale-2026-11-25`](bundles/e274-model-repair-scale-2026-11-25/) | OMEGA-000000233 | 2026-11-25 |
| [`e273-active-scales-2026-11-25`](bundles/e273-active-scales-2026-11-25/) | OMEGA-000000231 | 2026-11-25 |
| [`e270-quotient-organism-2026-11-25`](bundles/e270-quotient-organism-2026-11-25/) | OMEGA-000000229 | 2026-11-25 |
| [`e269-complete-identifiability-2026-11-25`](bundles/e269-complete-identifiability-2026-11-25/) | OMEGA-000000228 | 2026-11-25 |
| [`e271-active-identification-2026-11-25`](bundles/e271-active-identification-2026-11-25/) | OMEGA-000000227 | 2026-11-25 |
| [`e272-active-identification-2026-11-25`](bundles/e272-active-identification-2026-11-25/) | OMEGA-000000225 | 2026-11-25 |
| [`e268-complete-solver-2026-11-25`](bundles/e268-complete-solver-2026-11-25/) | OMEGA-000000224 | 2026-11-25 |
| [`e267-canonical-index-v3-2026-11-25`](bundles/e267-canonical-index-v3-2026-11-25/) | OMEGA-000000222 | 2026-11-25 |
| [`e265-exact-structure-2026-11-25`](bundles/e265-exact-structure-2026-11-25/) | OMEGA-000000221 | 2026-11-25 |
| [`e262-reproducible-organism-2026-11-25`](bundles/e262-reproducible-organism-2026-11-25/) | OMEGA-000000218 | 2026-11-25 |
| [`e266-canonical-index-v2-2026-11-25`](bundles/e266-canonical-index-v2-2026-11-25/) | OMEGA-000000217 | 2026-11-25 |
| [`e265-beam-grammar-2026-11-25`](bundles/e265-beam-grammar-2026-11-25/) | OMEGA-000000216 | 2026-11-25 |
| [`e264-larger-grammar-2026-11-25`](bundles/e264-larger-grammar-2026-11-25/) | OMEGA-000000215 | 2026-11-25 |
| [`e263-heldout-structure-2026-11-25`](bundles/e263-heldout-structure-2026-11-25/) | OMEGA-000000213 | 2026-11-25 |
| [`e261-dnf-replication-2026-11-25`](bundles/e261-dnf-replication-2026-11-25/) | OMEGA-000000212 | 2026-11-25 |
| [`e258-ultimate-rsi-2026-11-25`](bundles/e258-ultimate-rsi-2026-11-25/) | OMEGA-000000211 | 2026-11-25 |
| [`e259-dnf-structure-2026-11-25`](bundles/e259-dnf-structure-2026-11-25/) | OMEGA-000000210 | 2026-11-25 |
| [`e238-organism-knowledge-2026-11-25`](bundles/e238-organism-knowledge-2026-11-25/) | OMEGA-000000209 | 2026-11-25 |
| [`e256-canonical-index-2026-11-25`](bundles/e256-canonical-index-2026-11-25/) | OMEGA-000000207 | 2026-11-25 |
| [`e255-graph-cv-2026-11-25`](bundles/e255-graph-cv-2026-11-25/) | OMEGA-000000205 | 2026-11-25 |
| [`e252-winners-curse-2026-11-25`](bundles/e252-winners-curse-2026-11-25/) | OMEGA-000000204 | 2026-11-25 |
| [`e253-nested-cv-2026-11-25`](bundles/e253-nested-cv-2026-11-25/) | OMEGA-000000203 | 2026-11-25 |
| [`e248-robust-rsi-2026-11-25`](bundles/e248-robust-rsi-2026-11-25/) | OMEGA-000000200 | 2026-11-25 |
| [`e251-costseq-2026-11-25`](bundles/e251-costseq-2026-11-25/) | OMEGA-000000201 | 2026-11-25 |
| [`e250-synth-checkpoints-2026-11-25`](bundles/e250-synth-checkpoints-2026-11-25/) | OMEGA-000000198 | 2026-11-25 |
| [`e249-graph-policies-2026-11-25`](bundles/e249-graph-policies-2026-11-25/) | OMEGA-000000192 | 2026-11-25 |
| [`e247-code-policies-2026-11-25`](bundles/e247-code-policies-2026-11-25/) | OMEGA-000000189 | 2026-11-25 |
| [`e245-recursive-ast-2026-11-25`](bundles/e245-recursive-ast-2026-11-25/) | OMEGA-000000188 | 2026-11-25 |
| [`e244-integer-policy-2026-11-25`](bundles/e244-integer-policy-2026-11-25/) | OMEGA-000000185 | 2026-11-25 |
| [`e243-breakthrough-2026-11-25`](bundles/e243-breakthrough-2026-11-25/) | OMEGA-000000184 | 2026-11-25 |
| [`e242-ood-selectors-2026-11-25`](bundles/e242-ood-selectors-2026-11-25/) | OMEGA-000000182 | 2026-11-25 |
| [`e240-unified-organism-2026-11-25`](bundles/e240-unified-organism-2026-11-25/) | OMEGA-000000180 | 2026-11-25 |
| [`e241-model-selectors-2026-11-25`](bundles/e241-model-selectors-2026-11-25/) | OMEGA-000000179 | 2026-11-25 |
| [`e236-knowledge-retention-transfer-2026-11-25`](bundles/e236-knowledge-retention-transfer-2026-11-25/) | OMEGA-000000175 | 2026-11-25 |
| [`e239-model-policies-2026-11-25`](bundles/e239-model-policies-2026-11-25/) | OMEGA-000000174 | 2026-11-25 |
| [`e237-campaign-2026-11-25`](bundles/e237-campaign-2026-11-25/) | OMEGA-000000171 | 2026-11-25 |
| [`e237-persistent-organism-2026-11-25`](bundles/e237-persistent-organism-2026-11-25/) | OMEGA-000000170 | 2026-11-25 |
| [`e235-coverage-nonidentity-2026-11-24`](bundles/e235-coverage-nonidentity-2026-11-24/) | OMEGA-000000169 | 2026-11-25 |
| [`e234-governed-nonidentity-2026-11-24`](bundles/e234-governed-nonidentity-2026-11-24/) | OMEGA-000000165 | 2026-11-24 |
| [`e233-forensic-2026-11-24`](bundles/e233-forensic-2026-11-24/) | OMEGA-000000163 | 2026-11-24 |
| [`e232-content-transfer-2026-11-24`](bundles/e232-content-transfer-2026-11-24/) | OMEGA-000000162 | 2026-11-24 |
| [`e181-compounding-chains-2026-11-24`](bundles/e181-compounding-chains-2026-11-24/) | OMEGA-000000159 | 2026-11-24 |
| [`e231-open-world-2026-11-24`](bundles/e231-open-world-2026-11-24/) | OMEGA-000000158 | 2026-11-24 |
| [`e205-new-families-2026-11-24`](bundles/e205-new-families-2026-11-24/) | OMEGA-000000156 | 2026-11-24 |
| [`e203-new-families-2026-11-24`](bundles/e203-new-families-2026-11-24/) | OMEGA-000000153 | 2026-11-24 |
| [`e200-library-rules-2026-11-24`](bundles/e200-library-rules-2026-11-24/) | OMEGA-000000151 | 2026-11-24 |
| [`e202-equal-search-2026-11-24`](bundles/e202-equal-search-2026-11-24/) | OMEGA-000000150 | 2026-11-24 |
| [`e201-program-disjoint-2026-11-24`](bundles/e201-program-disjoint-2026-11-24/) | OMEGA-000000148 | 2026-11-24 |
| [`e196-adaptive-lml-gp-organism-2026-11-24`](bundles/e196-adaptive-lml-gp-organism-2026-11-24/) | OMEGA-000000147 | 2026-11-24 |
| [`e195-multidomain-rsi-organism-2026-11-24`](bundles/e195-multidomain-rsi-organism-2026-11-24/) | OMEGA-000000145 | 2026-11-24 |
| [`e187-strengthened-learner-2026-11-24`](bundles/e187-strengthened-learner-2026-11-24/) | OMEGA-000000144 | 2026-11-24 |
| [`e192-drift-recovery-2026-11-24`](bundles/e192-drift-recovery-2026-11-24/) | OMEGA-000000143 | 2026-11-24 |
| [`e180-prereg-chain-2026-11-24`](bundles/e180-prereg-chain-2026-11-24/) | OMEGA-000000142 | 2026-11-24 |
| [`e186-compounding-conditions-2026-11-24`](bundles/e186-compounding-conditions-2026-11-24/) | OMEGA-000000138 | 2026-11-24 |
| [`e183-rsi-capability-stack-2026-11-24`](bundles/e183-rsi-capability-stack-2026-11-24/) | OMEGA-000000136 | 2026-11-24 |
| [`e184-rsi-compounding-2026-11-24`](bundles/e184-rsi-compounding-2026-11-24/) | OMEGA-000000137 | 2026-11-24 |
| [`e185-audit-of-e184-2026-11-24`](bundles/e185-audit-of-e184-2026-11-24/) | OMEGA-000000135 | 2026-11-24 |
| [`e179-compounding-generations-2026-11-24`](bundles/e179-compounding-generations-2026-11-24/) | OMEGA-000000131 | 2026-11-24 |
| [`e174-harder-benchmarks-2026-11-24`](bundles/e174-harder-benchmarks-2026-11-24/) | OMEGA-000000128 | 2026-11-24 |
| [`e175-advanced-software-math-2026-11-24`](bundles/e175-advanced-software-math-2026-11-24/) | OMEGA-000000127 | 2026-11-24 |
| [`e173-real-benchmarks-2026-11-24`](bundles/e173-real-benchmarks-2026-11-24/) | OMEGA-000000126 | 2026-11-24 |
| [`e169-document-accuracy-reader-2026-11-24`](bundles/e169-document-accuracy-reader-2026-11-24/) | OMEGA-000000124 | 2026-11-24 |
| [`e172-self-improved-process-2026-11-24`](bundles/e172-self-improved-process-2026-11-24/) | OMEGA-000000123 | 2026-11-24 |
| [`e170-second-order-rsi-2026-11-24`](bundles/e170-second-order-rsi-2026-11-24/) | OMEGA-000000122 | 2026-11-24 |
| [`e168-generalization-firewall-2026-11-24`](bundles/e168-generalization-firewall-2026-11-24/) | OMEGA-000000115 | 2026-11-24 |
| [`e167-written-vs-chosen-2026-11-24`](bundles/e167-written-vs-chosen-2026-11-24/) | OMEGA-000000114 | 2026-11-24 |
| [`e166-generalization-firewall-2026-11-24`](bundles/e166-generalization-firewall-2026-11-24/) | OMEGA-000000111 | 2026-11-24 |
| [`e162-generalization-2026-11-23`](bundles/e162-generalization-2026-11-23/) | OMEGA-000000104 | 2026-11-24 |
| [`e164-preregistered-integration-2026-11-24`](bundles/e164-preregistered-integration-2026-11-24/) | OMEGA-000000103 | 2026-11-24 |
| [`e163-recursive-generalization-2026-11-24`](bundles/e163-recursive-generalization-2026-11-24/) | OMEGA-000000102 | 2026-11-24 |
| [`e165-self-improver-breakthrough-2026-11-24`](bundles/e165-self-improver-breakthrough-2026-11-24/) | OMEGA-000000101 | 2026-11-24 |
| [`e155-superorganism-test-2026-11-23`](bundles/e155-superorganism-test-2026-11-23/) | OMEGA-000000099 | 2026-11-24 |
| [`e154-claude-research-phase1-2026-11-23`](bundles/e154-claude-research-phase1-2026-11-23/) | OMEGA-000000090 | 2026-11-23 |
| [`e157-research-organism-2026-11-23`](bundles/e157-research-organism-2026-11-23/) | OMEGA-000000088 | 2026-11-23 |
| [`e158-unified-superorganism-2026-11-23`](bundles/e158-unified-superorganism-2026-11-23/) | OMEGA-000000091 | 2026-11-23 |
| [`e159-meta-rsi-superorganism-2026-11-23`](bundles/e159-meta-rsi-superorganism-2026-11-23/) | OMEGA-000000092 | 2026-11-23 |
| [`e160-wallbreaker-superorganism-2026-11-23`](bundles/e160-wallbreaker-superorganism-2026-11-23/) | OMEGA-000000089 | 2026-11-23 |
| [`e154-claude-research-r2-2026-11-23`](bundles/e154-claude-research-r2-2026-11-23/) | OMEGA-000000087 | 2026-11-23 |
| [`e155-superorganism-preregistration-2026-11-23`](bundles/e155-superorganism-preregistration-2026-11-23/) | OMEGA-000000086 | 2026-11-23 |
| [`e156-atlas-replication-2026-11-23`](bundles/e156-atlas-replication-2026-11-23/) | OMEGA-000000085 | 2026-11-23 |
| [`e151-self-writing-research-2026-11-23`](bundles/e151-self-writing-research-2026-11-23/) | OMEGA-000000084 | 2026-11-23 |
| [`e152-compounding-code-2026-11-23`](bundles/e152-compounding-code-2026-11-23/) | OMEGA-000000083 | 2026-11-23 |
| [`e147-diagnosing-proposer-2026-11-22`](bundles/e147-diagnosing-proposer-2026-11-22/) | OMEGA-000000079 | 2026-11-23 |
| [`e146-rsi-acceptance-fix-2026-11-22`](bundles/e146-rsi-acceptance-fix-2026-11-22/) | OMEGA-000000078 | 2026-11-23 |
| [`e145-mass-scale-research-2026-11-22`](bundles/e145-mass-scale-research-2026-11-22/) | OMEGA-000000077 | 2026-11-23 |
| [`e136-rsi-2026-11-21`](bundles/e136-rsi-2026-11-21/) | OMEGA-000000076 | 2026-11-23 |
| [`e131-rsi-2026-11-21`](bundles/e131-rsi-2026-11-21/) | OMEGA-000000073 | 2026-11-23 |
| [`e132-rsi-2026-11-21`](bundles/e132-rsi-2026-11-21/) | OMEGA-000000074 | 2026-11-23 |
| [`e135-rsi-2026-11-21`](bundles/e135-rsi-2026-11-21/) | OMEGA-000000075 | 2026-11-23 |
| [`e130-rsi-2026-11-21`](bundles/e130-rsi-2026-11-21/) | OMEGA-000000072 | 2026-11-23 |
| [`e129-rsi-2026-11-21`](bundles/e129-rsi-2026-11-21/) | OMEGA-000000071 | 2026-11-23 |
