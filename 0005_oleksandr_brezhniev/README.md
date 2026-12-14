# 0005 — Oleksandr Brezhniev

| | |
|-|-|
| Attestation | [0005_oleksandr_brezhniev_attestation.md](./0005_oleksandr_brezhniev_attestation.md) |
| Signature | [0005_oleksandr_brezhniev_attestation.md.sig](./0005_oleksandr_brezhniev_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ECDSA P-521 `SHA256:A1kkcykCqWfePBddKBKxJM8siFMjLXuD/lhxYVV3yUk` |
| Where to get it | <https://api.github.com/users/OBrezhniev/ssh_signing_keys>, the SSH signing keys of the GitHub account |

Run these two commands in this folder:

```bash
curl -s https://api.github.com/users/OBrezhniev/ssh_signing_keys | jq -r '.[].key' | sed 's/^/OBrezhniev /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I OBrezhniev -n file \
  -s 0005_oleksandr_brezhniev_attestation.md.sig < 0005_oleksandr_brezhniev_attestation.md
```

The first one writes every SSH signing key of that GitHub account to a list of allowed
signers. The second one must report a good signature made with the key above.
