<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qedran-dark.svg">
  <img src="assets/qedran-light.svg" width="360" alt="QEDRAN — Quod Erat Demonstrandum.">
</picture>

# ICMPv4 and ICMPv6 messages

[Qedran](https://github.com/glebvmx/rattler) · **Designed for AI. Verified by mathematics.**

Design only. No properties of this library have been proved yet. Full compiler correctness remains open.

[Русский](README.ru.md) · [Roadmap](ROADMAP.md) · [Handoff](HANDOFF.md)

One Qedran library for ICMPv4 and ICMPv6. Its first consumer will be a two-port static router. The library will decide whether a reply is allowed and return the encoded message to the caller.

**Planning stage.** This repository contains design and acceptance criteria. No executable, verified library or release is available yet.

Use [rattler-ip](https://github.com/glebvmx/rattler-ip) for address types and checksum arithmetic. [rattler-ndp](https://github.com/glebvmx/rattler-ndp) will consume ICMPv6 framing. [Qedran NOS](https://github.com/glebvmx/rattler-nos) 0.2.0 will own packet transmission.
