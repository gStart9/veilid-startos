# Security Policy

## Reporting a vulnerability

Email [george@start9.com](mailto:george@start9.com) to report a vulnerability in this package. Please don't open a public issue or pull request for a vulnerability. Give the maintainer a chance to fix the problem before you publish it. If you have a disclosure date in mind, say so in your report.

Include the following in your report:

- The package version that you tested, as StartOS shows it.
- What an attacker gains, and what access the attacker needs to start.
- Steps to reproduce the problem.
- Whether you want credit, and the name that you want credited.

## Encrypting your report

Encrypt your report to one of the two OpenPGP keys below. Both keys belong to `G <george@start9.com>`, and the public key files are in this repository.

### Default key: NIST P-521

Any OpenPGP tool can use this key, including GnuPG 2.2 and newer, Sequoia, OpenPGP.js and Proton Mail. The public key is [`security-key.asc`](security-key.asc).

```
58EE EF32 CF89 3CD7 1274  DACD 6E0A 9CAC C1DE 8722
```

```
gpg --import security-key.asc
gpg --encrypt --armor --recipient 58EEEF32CF893CD71274DACD6E0A9CACC1DE8722 report.txt
```

### Post-quantum key: Ed448 with ML-KEM-1024 + X448

A report encrypted to this key stays secret as long as either ML-KEM-1024 or X448 holds up. Only GnuPG 2.5 and newer can encrypt to this key; other OpenPGP tools can't read it. The public key is [`security-key-pq.asc`](security-key-pq.asc).

```
F78A 95DD 0D89 D2F1 3982 51D8 03C0 36CE 5556 3C25 40FA 6C78 C376 B35E 0E64 8D88
```

```
gpg --import security-key-pq.asc
gpg --encrypt --armor --recipient F78A95DD0D89D2F1398251D803C036CE55563C2540FA6C78C376B35E0E648D88 report.txt
```

## Scope

This repository packages Veilid for StartOS. Report a flaw here if the flaw is in the packaging: the manifest, the ports that the package binds, the JSON API's exposure on the StartOS bridge, the actions, the health check, the settings that the package writes to `veilid-server.conf`, and the backups.

Report a flaw in `veilid-server` itself, one that any Veilid node also has, to the upstream project at [veilid/veilid](https://gitlab.com/veilid/veilid). Report a flaw in StartOS to Start9, following the [StartOS security policy](https://github.com/Start9Labs/start-technologies/blob/master/SECURITY.md).
