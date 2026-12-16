# 0008 — Xavier Pinsach

| | |
|-|-|
| Attestation | [0008_xavier_pinsach_attestation.md](./0008_xavier_pinsach_attestation.md) |
| Signature | [0008_xavier_pinsach_attestation.md.sig](./0008_xavier_pinsach_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:p6UGvlaFjOoBJYTbkPoKOuPmgI2EEJaBC+NJy6GU/j0` |
| Where to get it | <https://api.github.com/users/xavi-pinsach/ssh_signing_keys>, the SSH signing keys of the GitHub account |

Run these two commands in this folder:

```bash
curl -s https://api.github.com/users/xavi-pinsach/ssh_signing_keys | jq -r '.[].key' | sed 's/^/xavi-pinsach /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I xavi-pinsach -n file \
  -s 0008_xavier_pinsach_attestation.md.sig < 0008_xavier_pinsach_attestation.md
```

The first one writes every SSH signing key of that GitHub account to a list of allowed
signers. The second one must report a good signature made with the key above.
