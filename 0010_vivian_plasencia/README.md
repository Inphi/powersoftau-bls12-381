# 0010 — Vivian Plasencia

| | |
|-|-|
| Attestation | [0010_vivian_plasencia_attestation.md](./0010_vivian_plasencia_attestation.md) |
| Signature | [0010_vivian_plasencia_attestation.md.sig](./0010_vivian_plasencia_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:kVd26gtojMk7BORTchptbm0VKpii5rqtQdgzRo1nVe0` |
| Where to get it | <https://api.github.com/users/vplasencia/ssh_signing_keys>, the SSH signing keys of the GitHub account |

Run these two commands in this folder:

```bash
curl -s https://api.github.com/users/vplasencia/ssh_signing_keys | jq -r '.[].key' | sed 's/^/vplasencia /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I vplasencia -n file \
  -s 0010_vivian_plasencia_attestation.md.sig < 0010_vivian_plasencia_attestation.md
```

The first one writes every SSH signing key of that GitHub account to a list of allowed
signers. The second one must report a good signature made with the key above.
