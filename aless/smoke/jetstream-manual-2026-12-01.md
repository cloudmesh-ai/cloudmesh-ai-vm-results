# Jetstream2 Live VM Smoke Test

**Date:** December 1, 2026
**Contributor:** aless
**Provider:** Jetstream2 (OpenStack)
**Cloudmesh version:** 7.2.0.dev1
**Test type:** Manual live VM lifecycle verification

## Configuration

| Setting | Value |
|---|---|
| Image | Featured-Ubuntu22 |
| Flavor | m3.small (2 vCPUs, 6144 MB RAM) |
| Network | auto_allocated_network |
| SSH keypair | cloudmesh-smoke-dec2026 |
| Floating IP | Disabled (--noip) |

## Temporary VM

- Name: aless-js2-smoke-1201-2333-05f284
- ID: 0c6b4042-5e36-4f95-999f-6fff936071ab

## Results

| Operation | Result |
|---|---|
| OpenStack authentication | PASS |
| Image and flavor discovery | PASS |
| SSH keypair verification | PASS |
| VM creation through Cloudmesh | PASS |
| VM reached ACTIVE state | PASS |
| VM listing through Cloudmesh | PASS |
| OpenStack server inspection | PASS |
| VM deletion through Cloudmesh | PASS |
| Independent deletion confirmation | PASS |
| Existing VM preservation | PASS |

## Commands Executed

Create:

    cmx vm start aless-js2-smoke-1201-2333-05f284 --cloud jetstream --noip

List:

    cmx vm list vms --cloud jetstream

Delete:

    cmx vm delete aless-js2-smoke-1201-2333-05f284 --cloud jetstream

Verify:

    openstack --os-cloud jetstream server list -c ID -c Name -c Status -f table

## Observations

1. Expired application credentials initially caused HTTP 401.
   New credentials restored authentication.
2. The initial registered SSH keypair did not match the local public key.
   A new matching keypair was registered for the smoke test.
3. The Jetstream network was explicitly configured by UUID.
4. Cloudmesh successfully created, listed, and deleted the temporary VM.
5. OpenStack deletion was asynchronous: the VM initially remained visible
   but was subsequently confirmed absent.
6. Cloudmesh Doctor passed all six Jetstream-specific checks.
   WSL2 and Multipass version checks still failed independently.

## Final State

- Temporary smoke-test VM: DELETED and independently verified.
- Existing secure-ai-devops VM: SHELVED_OFFLOADED and preserved.

## Limitations

- Official Jetstream pytest smoke suite not executed.
- Remote SSH execution not tested.
- No floating IP allocated for this test.
- No performance benchmark performed.

## Conclusion

The live manual Jetstream2 create/list/delete lifecycle test passed.
OpenStack independently confirmed the successful cleanup.
