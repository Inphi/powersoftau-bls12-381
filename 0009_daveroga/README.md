# 0009 — David Rodríguez García

| | |
|-|-|
| Attestation | [0009_daveroga_attestation.md](./0009_daveroga_attestation.md) |
| Signature | [0009_daveroga_attestation.md.sig](./0009_daveroga_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:QSBnwkjFSsotH7YuymdbgpJjCIjMaGJOE/UKKcOj0aQ` |
| Where to get it | <https://github.com/daveroga.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/daveroga.keys | sed 's/^/daveroga /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I daveroga -n file \
  -s 0009_daveroga_attestation.md.sig < 0009_daveroga_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed signers. The
second one must report a good signature made with the key above.