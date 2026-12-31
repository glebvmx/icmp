# rattler-icmp

[Русский](README.ru.md) · [Roadmap](ROADMAP.md) · [Handoff](HANDOFF.md)

One Rattler library for ICMPv4 and ICMPv6. Its first consumer will be a two-port static router. The library will decide whether a reply is allowed and return the encoded message to the caller.

**Planning stage.** This repository contains design and acceptance criteria. No executable, verified library or release is available yet.

Use [rattler-ip](https://github.com/glebvmx/rattler-ip) for address types and checksum arithmetic. [rattler-ndp](https://github.com/glebvmx/rattler-ndp) will consume ICMPv6 framing. [Rattler NOS](https://github.com/glebvmx/rattler-nos) 0.2.0 will own packet transmission.
