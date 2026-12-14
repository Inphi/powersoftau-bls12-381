# 0006 — mandrigin

| | |
|-|-|
| Attestation | [0006_mandrigin_attestation.md](./0006_mandrigin_attestation.md) |
| Signature | [0006_mandrigin_attestation.md.asc](./0006_mandrigin_attestation.md.asc) |

## Checking the signature

The attestation is signed with GPG. The signature is detached: it is the `.asc` file.

| | |
|-|-|
| Key | `4A22807C22594963` |
| Where to get it | <https://github.com/mandrigin.gpg> |

Run these two commands in this folder:

```bash
curl -s https://github.com/mandrigin.gpg | gpg --import
gpg --verify 0006_mandrigin_attestation.md.asc 0006_mandrigin_attestation.md
```

The first one imports every key of that GitHub account. The second one must report a good
signature made with the key above.
