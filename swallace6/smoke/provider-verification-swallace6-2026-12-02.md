# December 2, 2026 — Cloudmesh Provider Verification and Smoke-Test Evidence

**Contributor:** `swallace6` (`AnieWall`)  
**Course:** CS 388/488 — Cloud Computing, DevOps, and AI  
**Report date:** December 2, 2026 (CST)  
**Evidence type:** Summary of observed unit tests and partial live smoke tests; **not** an automatically generated benchmark JSON result.

## Results

| Provider / activity | Verified outcome | Limitations |
|---|---|---|
| Multipass provider and VM CLI regression tests | **56 passed** after rebase (32 Multipass tests and 24 VM CLI tests); PR #190 reports 15.16 seconds | Automated tests passed, but live Windows Hyper-V guest execution was blocked by `IP not available`. This is not a successful live lifecycle smoke test. |
| Jetstream2 | `cmx vm list vms --cloud jetstream` succeeded and listed three existing VMs | No new complete create/stop/delete lifecycle smoke test was verified for this period. |
| Chameleon KVM@TACC | One-hour lease created and Cloudmesh reported a successful server start | Nova subsequently recorded the instance being deleted before the expected lease expiry; full lifecycle smoke test incomplete. |
| Targeted OpenStack/Chameleon unit suite | **17 passed** | These are unit tests, not evidence of a successful live lifecycle. |
| Public clouds (AWS, Azure, GCP) | No current-period test result verified | Not tested/verified for this reporting period. |

## Chameleon Incident Evidence

- **VM name:** `swallace6-cmx-smoke-20261202`
- **Nova server UUID:** `8c62b502-c055-4b79-8da2-ed8b14cbc25d`
- **Lease UUID:** `86147abd-17f0-4394-a19e-0983e8ae95f1`
- **CREATE:** `req-0ead1643-d1ab-4149-beb1-47ce2b846108`, started `2026-12-03T00:42:16Z`, success event completed `00:42:22Z`.
- **DELETE:** `req-ae622ed5-b12d-441d-8518-ecf9af6c1973`, started `2026-12-03T00:43:15Z`, success event completed `00:43:17Z`.
- The CREATE and DELETE records bear **different Keystone user IDs** in the same project; the initiator and reason for deletion are **unknown**.
- Subsequent `cmx vm info` returned HTTP 404, and a later `cmx vm status` did not list the original VM.
- The one-hour reservation was expected to end around **7:41 PM CST**; its exact end timestamp and final lease state have not been independently confirmed.

[Full Chameleon incident report](https://github.com/cloudmesh-ai-luc/AnieWall/blob/main/assignments/reports/2026-12-02-chameleon-kvm-tacc-incident.md)

## Related Code Contributions and Course Status

- [Multipass PR #190 — Propagate Guest Execution Failures](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/190) — 56 reported post-rebase passing tests; PR open when this summary was prepared.
- [Chameleon Issue #123](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/123) and [merged PR #132](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/132) — previous deletion-target safety fix. The December 2 incident does not establish a regression of this fix.
- [Individual coursework STATUS.md](https://github.com/cloudmesh-ai-luc/AnieWall/blob/main/assignments/STATUS.md)

## Raw Evidence Availability and Publication Limits

The following local log filenames were reported in `~/work/cmx-dec03-evidence/`:

- `multipass-post-rebase-2026-12-02.txt`
- `openstack-unit-2026-12-02.txt`
- `jetstream-list-2026-12-02.txt`
- `chameleon-launch-2026-12-02.txt`
- `chameleon-info-2026-12-02.txt`
- `chameleon-status-2026-12-02.txt`
- `chameleon-nova-action-details-2026-12-02.txt`

**The underlying raw logs are not included in this report and have not been verified for safe public release.** Sanitize credentials, tokens, private IPs when sensitive, and cloud configuration before publishing raw logs. The previous automated Multipass smoke-test JSON/TXT files from October 15 remain in this results repository as separate historical evidence.

**Overall outcome:** December 2 provider verification and partial smoke testing documented; a complete new end-to-end smoke result for each required provider was **not** achieved.
