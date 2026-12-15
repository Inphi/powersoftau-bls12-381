# 0007 — moven0831

| | |
|-|-|
| Attestation | [0007_moven_attestation.md](./0007_moven_attestation.md) |
| Signature | [0007_moven_attestation.md.sig](./0007_moven_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:/vfpw11GoZW2zkoJur5XZZhMPHAVFkO02sSMM7AXSQ8` |
| Where to get it | <https://github.com/moven0831.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/moven0831.keys | sed 's/^/moven0831 /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I moven0831 -n file \
  -s 0007_moven_attestation.md.sig < 0007_moven_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed signers. The
second one must report a good signature made with the key above.
