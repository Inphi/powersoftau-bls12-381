# 0004 — Vikas Rushi

| | |
|-|-|
| Attestation | [0004_vikas_rushi_attestation.md](./0004_vikas_rushi_attestation.md) |
| Signature | [0004_vikas_rushi_attestation.md.sig](./0004_vikas_rushi_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:mHblcAKzvbRbzLBAkLeQ1lD3FrpdRZgSa9FqQd3ggU0` |
| Where to get it | <https://github.com/0xvikasrushi.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/0xvikasrushi.keys | sed 's/^/0xvikasrushi /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I 0xvikasrushi -n file \
  -s 0004_vikas_rushi_attestation.md.sig < 0004_vikas_rushi_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed signers. The
second one must report a good signature made with the key above.
