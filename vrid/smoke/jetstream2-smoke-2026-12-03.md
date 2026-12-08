# Jetstream2 Manual CMX Smoke Test

**Date:** December 3, 2026  
**Contributor:** vrideauxx  
**Cloudmesh branch:** class  
**Provider:** Jetstream2  
**Environment:** Windows Git Bash, Python 3.15 virtual environment

## Objective

Verify basic Jetstream2 VM lifecycle operations through Cloudmesh CMX using a temporary instance separate from the semester project.

## Test Configuration

- Test VM: `smoke-vrid-dec03`
- Image: `Featured-Minimal-Ubuntu24`
- Flavor: `m3.small`
- SSH user: `ubuntu`
- Cloudmesh configuration: Existing authenticated Jetstream2 environment

## Verification Results

| Operation | Result |
|---|---|
| CMX provider authentication | PASS |
| VM listing | PASS |
| Image discovery | PASS |
| Flavor discovery | PASS |
| VM creation | PASS |
| VM ACTIVE status | PASS |
| Floating IP assignment | PASS |
| VM information retrieval | PASS |
| Direct SSH authentication | PASS |
| Remote uptime command | PASS |
| VM deletion | PASS |
| Verify removal from VM inventory | PASS |
| Automatic CMX SSH verification | FAILED |

## Commands Executed

1. `cmx vm --cloud jetstream list`
2. `cmx vm --cloud jetstream flavor`
3. `cmx vm --cloud jetstream image`
4. `cmx vm --cloud jetstream start smoke-vrid-dec03 --ip yes`
5. `cmx vm --cloud jetstream info smoke-vrid-dec03`
6. `ssh -o BatchMode=yes -o ConnectTimeout=10 -o IdentitiesOnly=yes -o StrictHostKeyChecking=yes -i ~/.ssh/488_JSkey.pem ubuntu@149.165.149.158 uptime`
7. `cmx vm --cloud jetstream delete smoke-vrid-dec03`
8. `cmx vm --cloud jetstream list`

## Results and Observations

CMX successfully provisioned the temporary Jetstream2 instance, which reached ACTIVE status. A floating IP was successfully assigned.

The initial CMX start operation aborted during automatic SSH verification after invoking an OpenStack CLI subprocess. The subprocess reported missing `fcntl` support and missing `auth-url` configuration.

Direct SSH authentication using the configured private key succeeded, and the remote `uptime` command completed.

The temporary VM was deleted after testing. A final CMX inventory check confirmed that the smoke-test instance was no longer present.

The separate semester-project VM, `secure-ai-devops`, remained shelved and was not modified.

## Limitations

- This was a manually executed CMX smoke test, not a passing run of the repository's automated Jetstream2 pytest lifecycle test.
- Automatic CMX SSH verification failed in the Windows environment.
- The test did not validate all optional provider functionality or SSH key-management operations.
- No provider source code was modified for this test.

## Conclusion

The manual smoke test verified Jetstream2 VM creation, discovery, floating IP assignment, SSH connectivity, remote command execution, and deletion through the Cloudmesh environment.

Automatic SSH verification remains an observed compatibility/configuration issue requiring separate investigation.
