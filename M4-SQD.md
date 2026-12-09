# ELSD M4-SQD preregistration — timestamp record

Document:        ELSD_v6_M4_SQD_preregistration.md (revision 5)
SHA-256:         778df43471d4167155f13126171359223b0f6c45d84f20f0203183f3594af702
Private commit:  58beb7eb6eb892fda3b5ad0bc96b728e284888b9
Committed:       2026-12-08T19:49:40-08:00
Signature:       G (SSH, verified locally)
OpenTimestamps:  ELSD_v6_M4_SQD_preregistration.md.ots (verify with ots verify once anchored)

Verifier reviews, hashed before this record was created:
PREREG_REVIEW.md  8b0e102e38b2e8ebcb3e061db2a6a8e56a45dace0291da44f2a3c5a7810ba40c
PREREG_REVIEW_CONFIRMATIONS.md  2e9449ca1b188f3020c77143812213e1c7d3af150cea36337a08f3b4b318a37e

The preregistration is held privately. This record exists so its content can be
checked against this hash if disclosed later. No QPU time had been used for the
M4-SQD milestone when this record was committed.

The .ots proof is pending anchoring, which may take a few hours. Run
ots upgrade on the proof before citing it, and verify the upgraded proof
against the original preregistration using ots verify.

## Amendment 1

Document:        ELSD_v6_M4_SQD_amendment_1.md
SHA-256:         18b22806e8233f047ca7a396370d9b12955b71be0b5c31e3f62dc0955f644e2d
Private commit:  5e93da2fedaeccd9e0bde589f2fb1bcc2be53974
Committed:       2026-12-08T21:09:32-08:00
Signature:       G
OpenTimestamps:  ELSD_v6_M4_SQD_amendment_1.md.ots (anchor pending)

Written before the first main submission, before any execution, and before any
access to a hardware result. No QPU time had been used for the M4-SQD milestone
when this record was committed. The amendment changes no threshold, criterion or
guard; §A5 of the amendment lists what remains unaltered.

## Amendment 2

Document:        ELSD_v6_M4_SQD_amendment_2.md
SHA-256:         73fbbf5ff4ff2b868225094859b364c253bb5a1d72bdca4bbd20c711b5c79d53
Private commit:  d249fac301a900bee314df081f490b1f2ee2828c
Committed:       2026-12-08T21:47:25-08:00
Signature:       G
OpenTimestamps:  ELSD_v6_M4_SQD_amendment_2.md.ots (anchor pending)

Written before the first main submission, before any execution, and before any
access to a hardware result. Adds a decode-authentication control to the
calibration job, after the verifier established that particle-number survival
cannot authenticate bit ordering. Changes no threshold, criterion or guard;
section B3 lists what remains unaltered.

## Pre-run ledger chain

Ledger v1, written before the calibration job:

Document:        PRE_RUN_LEDGER_20261209T060829Z.json
SHA-256:         0298b0d7e768a421f2ac7949c45cee09b60179f0c3e705251692961fc2578b0d
Private commit:  d8b118dea6e4a64e18088379ca31a965d21bd09e
Committed:       2026-12-08T22:08:39-08:00
Signature:       G
OpenTimestamps:  PRE_RUN_LEDGER_20261209T060829Z.json.ots (anchor pending)

Ledger v1, addendum 1 (calibration pubs 2,000 shots each; the first calibration
submission was refused by the client library before upload and created no job):

Document:        LEDGER_v1_ADDENDUM_1.md
SHA-256:         25efd364bfa98cd754c5b80eec78fe819f0377fb93b1e278b4990ea791e854e7
Private commit:  f12e30fa128159885ae368030ce706d5891d6e61
Committed:       2026-12-08T22:09:22-08:00
Signature:       G
OpenTimestamps:  LEDGER_v1_ADDENDUM_1.md.ots (anchor pending)

Calibration job (IBM Quantum, ibm_kingston):

Job:             dccf170290vc7395e2vg
Created (IBM):   2026-12-09T06:09:32.205822Z  (= 2026-12-08T22:09:32-08:00)
Billed:          3 s
Content:         Amendment 2 B1 decode control (passed: declared occupation 336870
                 is the unique mode, 82.6% of 2,000 decoded shots) and 2,000 shots
                 of the main circuit for throughput only

Ledger v2, written after the calibration job and before any main submission:

Document:        PRE_RUN_LEDGER_20261209T061156Z.json
SHA-256:         713c6af9bae0c8f0659cb3a63663a5c3e91859ef77aa8f6a5baabb8263fe2cc7
Private commit:  b2be93918b02f677072cd876f3dd5e1ef4fba945
Committed:       2026-12-08T22:12:01-08:00
Signature:       G
OpenTimestamps:  PRE_RUN_LEDGER_20261209T061156Z.json.ots (anchor pending)

The ordering this records is

  d8b118d committed (06:08:39Z)  <  calibration job created (06:09:32Z)
    <  b2be939 committed (06:12:01Z)  <  main job submitted (after this record)

Ledger v1 fixes the rule that sets the primary shot count before any calibration
data exist: s = calibration shots / that pub's execution span, falling back to total
calibration shots / billed quantum seconds; primary = floor(105 s x s / 1000) x 1000.
The provider returned no per-pub span, so the fallback fired: s = 4,000 / 3 =
1,333.3 shots/s, primary = 140,000, contingencies 140,000 then 26,000. Ledger v2
records that result. The 140,000 is therefore the declared rule firing, not a
number chosen after seeing calibration data.

What an outsider can verify independently, and what rests on signed metadata only:

- The committer times above are part of SSH-signed commits, but a signer chooses
  them; they are attested, not independently witnessed.
- GitHub's server-side push record shows d8b118d, f12e30f and b2be939 first pushed
  together at 2026-12-09T16:21:10Z, after the calibration job. The OpenTimestamps
  proofs were requested at about 2026-12-09T16:24Z. So the link "ledger v1 before
  the calibration job" rests on the signed commit metadata alone; no independent
  witness predates the calibration job.
- The link "ledger v2, carrying 140,000, before the main job" is independently
  verifiable: this record, the GitHub push time and the OpenTimestamps proofs all
  precede the main job's IBM creation timestamp, which will be published with the
  sealed provider export.
- The calibration job's creation time is IBM's record and will appear in the same
  provider export.

The ledgers are held privately; this record exists so their content can be checked
against these hashes if disclosed later. Run ots upgrade on each proof before
citing it, then ots verify against the original file.
